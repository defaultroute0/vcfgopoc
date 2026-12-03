# VCF 9.1 PoC — VKS on NSX VPC (Distributed Transit Gateway + VNA)

**Purpose:** Part 1 lists what your teams need to have ready. Part 2 is the manual build, done in the vCenter and NSX Manager interfaces with no scripts. Together they cover adding **NSX VPC networking with a Distributed Transit Gateway (DTGW) and Virtual Network Appliance (VNA)** to an existing VCF 9.1 environment, then enabling the Supervisor and running **vSphere Kubernetes Service (VKS)** on it.

**Starting point:** VCF 9.1 is already installed (see [VCF 9.1 PoC Prerequisites](vcf-9.1-poc-prerequisites.md) for the base install) — vCenter, NSX Manager, ESXi hosts with vSAN. **VCF Automation (VCFA) is not required to build the VPC networking or the Supervisor.** Neither is a Harbor registry; see section 6.

**Version:** written for **VCF 9.1.2** (GA 24 Nov 2026). Bill of materials: NSX 9.1.2.0, vCenter and Supervisor 9.1.2.0, VKS Supervisor Service 3.7.1, VKS add-ons 3.7.0. If you are on 9.1.0 or 9.1.1, we recommend patching to 9.1.2 first.

**Easy-to-follow reference:** the [VCF Networking Encyclopedia](https://vmware.github.io/vcf-networking-encyclopedia/vcenter/) (VMware, written for VCF 9.1+) explains each component used here with diagrams and UI walkthroughs. Start with its [Supervisor on DTGW + VNA deployment guide](https://vmware.github.io/vcf-networking-encyclopedia/supervisor/2b2-deploy-DTGW_VNA/) and [Supervisor requirements](https://vmware.github.io/vcf-networking-encyclopedia/supervisor/2a-requirements/). It is linked below under each build step.

**Not required:** NSX Edge cluster, Tier-0 gateway, BGP, Avi load balancer. The VNA provides NAT, DHCP and the load balancer that VKS needs.

---

## What we will build

```
Your network ── External VLAN (one routed subnet) ── Distributed Transit Gateway
                                                       │   (runs on the ESXi hosts)
                                              VNA cluster (2 VMs: NAT, DHCP, load balancer)  
                                                       │
                                                NSX VPC (private subnets)
                                                       │
                                     Supervisor ── VKS Kubernetes clusters
```

1. Deploy a 2-node VNA cluster.
2. Create the External Connection (your VLAN), IP blocks and the Distributed Transit Gateway.
3. Create a VPC.
4. Enable the Supervisor on the VPC and deploy a test VKS cluster.

The detailed steps are in [Part 2](#part-2--poc-build-manual).

---

# Part 1 — Prerequisites

---

## 1. Network team

### 1.1 One external VLAN and subnet (new)

This is the only new VLAN. It connects the VPCs to your network.

| Item | What we need | Example |
|---|---|---|
| VLAN ID | A new, unused VLAN | `200` |
| Subnet | **A /24 is recommended.** Routable from your corporate network. | `192.168.200.0/24` |
| Gateway | An IP on your router or switch (SVI) in this subnet | `192.168.200.1` |
| Range for NSX | The rest of the subnet reserved for NSX. **No DHCP server on this VLAN and no other devices in this range.** | `192.168.200.10 – .254` |
| Trunking | Tagged on the uplinks of **every ESXi host** in the cluster | |
| L2 | The same VLAN (Layer 2) on every host that runs VPC workloads. Clusters spread across racks with Layer 3 between them are not supported in this model. | |
| MTU | 1500 is fine | |

**What the addresses are used for:** the Supervisor API, the API of each VKS cluster, each Kubernetes `LoadBalancer` service, and the outbound NAT address of each VPC and namespace. A /24 is comfortable for a POC. For production, size it for (clusters + load-balanced services + namespaces) and leave room to grow.

### 1.2 Private address ranges (not routed on your network)

These are used only inside NSX and Kubernetes. They must be unique: they must not overlap any network that the Supervisor or workloads need to reach (including your corporate ranges).

| Range | Size | Example | Purpose |
|---|---|---|---|
| Private transit gateway block | **/16** | `172.31.0.0/16` | Set on the transit gateway in NSX. Used for private subnets shared across VPCs. Our 9.1 notes found that a /24 makes VKS deployment fail, so use a /16. |
| Private (VPC) CIDR | /16 | `172.30.0.0/16` | Entered in the Supervisor wizard. The vSphere namespaces' VPCs, and so the **VKS cluster nodes**, get their subnets from this range. |
| VNA service range | /16, fixed | `100.64.0.0/16` | Created automatically by NSX and cannot be changed. Confirm you **do not use 100.64.0.0/16** anywhere the workloads need to reach. |
| Supervisor service CIDR | /16 (example) | `172.29.0.0/16` | Entered in the Supervisor wizard. Internal Kubernetes services of the Supervisor. |
| Pod and service ranges inside VKS clusters | per cluster | defaults `192.168.0.0/16` and `10.96.0.0/12` | Can be changed per cluster if they clash with your networks |

### 1.3 Addresses on the existing management network

On the existing VM management network (where vCenter and NSX Manager sit):

| Item | Count | Notes |
|---|---|---|
| VNA nodes | 2 static IPs | One per VNA node |
| Supervisor control plane | **5 consecutive static IPs** | 3 control-plane VMs, 1 floating IP, 1 spare used during upgrades |

### 1.4 Host overlay (check only)

VPC traffic uses the NSX overlay between hosts.

- If host TEPs were configured when VCF was installed, nothing more is needed. We will confirm this on the day.
- If they were not: we need a **TEP VLAN** with at least 2 IPs per host plus spares (DHCP or a static range), and **MTU ≥ 1700 (9000 recommended)** end to end on that VLAN.

---

## 2. DNS team

| Record | Type | Example |
|---|---|---|
| VNA node 1 and 2 | A **and** PTR | `vna-01.example.com`, `vna-02.example.com` |
| Supervisor API (optional) | A | `supervisor.example.com` → an address from the external range (we tell you the address after deployment) |

The Supervisor and the VKS nodes use your existing DNS and NTP servers. They must be reachable from the management network and from the external range (outbound NAT).

---

## 3. Firewall / security team

Only needed if a firewall sits between these networks. The full list for your versions is in Broadcom's port tool: <https://ports.broadcom.com/> (VCF 9.1, NSX, vSphere Supervisor).

| From | To | Ports | Why |
|---|---|---|---|
| Admin and developer networks | External range | TCP 443, TCP 6443 | Supervisor API (443), VKS cluster APIs (6443) |
| Users | External range | Application ports (for example 80, 443) | Applications published with `LoadBalancer` services |
| Supervisor management IPs | vCenter, NSX Manager | TCP 443 | Supervisor control plane |
| NSX Manager | VNA nodes | As listed in the port tool | VNA management |
| External range (outbound NAT) and management network | DNS, NTP | UDP/TCP 53, UDP 123 | Name resolution and time |
| External range (outbound NAT) | Internet: `projects.packages.broadcom.com`, and the VKS content library URL we provide | TCP 443 | Kubernetes images and add-ons (see section 5) |

---

## 4. Platform / vSphere team

### 4.1 Capacity

Free capacity in the vSphere cluster in addition to what is already running:

| Component | Approximate size |
|---|---|
| 2 VNA nodes (Medium) | Size by the number of VPCs (see section 7). Check per-size vCPU/RAM in the VCF 9.1 sizing guide. |
| Supervisor (3 control-plane VMs, Small) | ~4 vCPU, 16 GB RAM each |
| Test VKS cluster (1 control plane + 2 workers) | ~6 vCPU, 24 GB RAM, ~200 GB storage |

We will confirm exact sizes against the VCF 9.1 sizing guide before the build.

### 4.2 Access and accounts

- vCenter administrator and NSX administrator accounts for our engineer.
- A storage policy for the Supervisor and VKS (an existing vSAN policy is fine).
- A jump host on the management network with a browser, SSH client, `kubectl` and the `vcf` CLI (we can install the CLIs). Remote access to it tested **the day before**.

### 4.3 Licensing

The VCF licence covers NSX VPC, the VNA and VKS. No separate load balancer licence is needed.

---

## 5. Internet access or air-gapped?

VKS needs Kubernetes images and add-on packages. Tell us which applies:

- **Internet access (simplest):** outbound HTTPS from the external range and the management network to Broadcom's content library and registry (section 3). A proxy can be used; give us its address and any certificate.
- **No internet:** we need a **local container registry** (for example Harbor) and a **local content library** loaded with the VKS images. Plan an extra day for this.

---

## 6. Registry, add-ons and VCF Automation

**Short version:** the Supervisor and VKS do **not** need VCF Automation (VCFA) or a Harbor registry for this PoC. In our own VCF 9.1 lab we have run all of the following with **no Harbor at all**:
- Supervisor on VPC
- VKS clusters
- VKS upgrades
- The Argo CD Supervisor Service

Supervisor Services are added in vCenter from their YAML service definitions.

**What Broadcom's documentation says:**
- The 9.1 documentation describes a **Regional Harbor**, which VCFA deploys and manages for each region. It calls Regional Harbor a prerequisite for Supervisor Services, VKS add-ons, the VCF CLI and VKS clusters.
- It also lists Regional Harbor as a prerequisite in the [add a Supervisor Service](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/managing-supervisor-services-with-vsphere-iaas-control-plane/supervisor-service-life-cycle-management-and-consumption/add-a-vsphere-services-to-vcenter-server.html) and [upgrade VKS](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/managing-vsphere-kubernetes-service/installing-and-upgrading-the-tkg-service/upgrade-the-tkg-service-version.html) procedures.
- The same documentation also describes *"environments that do not use regional Harbor deployed through VCF Automation"*. In those environments, Harbor is an optional Supervisor Service ([Deploy Harbor Supervisor Service without VCFA](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/using-harbor-as-vcf-service/installing-and-configuring-harbor-and-contour/deploy-harbor-supervisor-service-in-vvf-without-vcfa.html)).

**Our view:** our lab confirms the path without VCFA and without Harbor works. However, the documentation is not consistent on this point. **We will confirm with Broadcom that it is supported before you take it to production.**

| Option | What you get | What it needs |
|---|---|---|
| **No VCFA, no Harbor** (PoC default) | Supervisor, VKS clusters, VKS upgrades, and Supervisor Services added from YAML (for example Argo CD) | Internet access from the Supervisor (section 5), or offline content |
| **No VCFA, Harbor as a Supervisor Service** | All of the above, plus a private registry for your own images. VKS clusters trust it automatically. | vCenter and Supervisor 9.1+; Harbor package 2.14.2+; Software Depot endpoint configured in vCenter; Supervisor internet access; VKS 3.6.1+; a load-balancer IP from the external range |
| **With VCFA (Regional Harbor)** | VCFA self-service (organizations, projects, namespaces) and the VCF services catalogue | Capacity and DNS for VCFA. Regional Harbor load-balancer IPs must be *"routable from every Supervisor and VKS cluster in the region"*. |

**Decision needed:** VCFA now, later, or not at all? Do you need a private registry for your own images?

---

## 7. Decisions for you

| Decision | Our recommendation |
|---|---|
| Number of VNA nodes | **2** (active/standby). With 1 node, a failure stops NAT, DHCP and load balancing. |
| VNA size | Sized by **number of VPCs**. Every vSphere namespace gets its own VPC, and the Supervisor uses one too. With 2 nodes: **Medium = up to 10 VPCs**, Large = 40, X-Large = 80 ([VCF Networking Encyclopedia](https://vmware.github.io/vcf-networking-encyclopedia/supervisor/2b2-deploy-DTGW_VNA/)). **Medium for the PoC.** The VNA serving a VPC cannot be changed later, so size it up front. |
| Default outbound NAT | **On.** Workloads reach your network and the internet through one shared address from the external range. |
| VCF Automation and registry | See section 6. Our PoC default is no VCFA and no Harbor. A Supervisor on VPC can be added to VCF Automation "All Apps" later; a Supervisor on VDS networking cannot. |
| Version | Patch to **9.1.2** before we start. When patching from 9.1.1, Broadcom's notes say **do not use "Upgrade All"** in VCF Operations; patch the fleet lifecycle component first. |

---

## Values to send us

```
External VLAN ID ............ ____
External subnet / gateway ... ____ / ____
Range reserved for NSX ...... ____ – ____
Private TGW block (/16) ..... ____
Private (VPC) CIDR .......... ____
Supervisor service CIDR ..... ____
VNA IPs (mgmt network) ...... ____ , ____
VNA FQDNs (A + PTR) ......... ____ , ____
Supervisor mgmt IPs (5) ..... ____ – ____
DNS servers / NTP servers ... ____ / ____
Host TEPs already set up? ... yes / no
Internet / proxy / air-gap .. ____
VCF version (9.1.x) ......... ____
VCFA: now / later / no ...... ____
Storage policy name ......... ____
```

## Checklist

```
Network
[ ] External VLAN trunked to every host; gateway configured; NSX range reserved (no DHCP)
[ ] External subnet routable from corporate network
[ ] Private TGW /16, Private (VPC) CIDR and service CIDR allocated, none overlapping
[ ] 100.64.0.0/16 confirmed unused
[ ] 2 VNA IPs + 5 consecutive Supervisor IPs on the management network
[ ] Host overlay present (or TEP VLAN + MTU provided)

DNS / firewall
[ ] VNA A + PTR records resolve
[ ] Firewall rules opened (if applicable)
[ ] Outbound HTTPS to Broadcom registry/content library, or local registry ready

Platform
[ ] VCF at 9.1.2 (or patch planned before the build)
[ ] VCFA and registry decision made (section 6)
[ ] Spare capacity for VNAs, Supervisor and a test cluster
[ ] vCenter + NSX admin accounts, storage policy
[ ] Jump host + remote access tested
```

---

---

# Part 2 — PoC build (manual)

Done by our engineer with your administrators, in the vCenter and NSX Manager interfaces. Example names use the `acme-poc` prefix and the example values from Part 1; substitute the values you sent.

**Allow:** about half a day for steps 1–5 and a further half day for steps 6–8, plus content download time.

### Step 1 — Confirm the starting point

- VCF is at **9.1.2** (VCF Operations → Fleet Management → Lifecycle).
- NSX Manager → System → Fabric → Hosts: every host in the cluster shows **Success**, with host TEPs configured (if VPC overlay is used).
- vSAN health is green and the storage policy for the Supervisor exists.

### Step 2 — Deploy the VNA cluster

*Reference: [VNA](https://vmware.github.io/vcf-networking-encyclopedia/vcenter/2b-vna/)*

NSX Manager → System → Fabric → **VNA Cluster** → Add (or vCenter → Configure → Networking → VNA Clusters).

| Field | Value |
|---|---|
| Cluster name | `acme-poc-vna01` |
| Form factor | Medium for the PoC (see section 7) |
| Node 1 | FQDN `vna-01.example.com`, the vSphere cluster, the vSAN datastore, VM management port group, **static IP** |
| Node 2 | **Clone** node 1 and change only the FQDN and IP (`vna-02.example.com`) |

**Check:** both nodes show **Success**, and both VMs are powered on in vCenter. With 2 nodes, high availability is active/standby.

### Step 3 — External connection and IP blocks

*Reference: [External Connection](https://vmware.github.io/vcf-networking-encyclopedia/vcenter/3a-external_connection/) · [IP Blocks](https://vmware.github.io/vcf-networking-encyclopedia/vcenter/3c-ip_block/)*

1. NSX Manager → Networking → VPC Connectivity → **External Connections** → Add:
   - Type: **Distributed VLAN Connection**
   - VLAN ID: the external VLAN (for example `200`)
   - Gateway: your router's IP on that VLAN (for example `192.168.200.1/24`)
2. NSX Manager → Networking → IP Address Pools → **IP Address Blocks** → Add:
   - `acme-poc-ipblock-external`: the range reserved for NSX (section 1.1), **Visibility = External**. Exclude the router's address and any other devices on the VLAN.
   - `acme-poc-ipblock-tgw`: the private transit gateway block, **must be /16**, **Visibility = Private**.

**Check:** both blocks show **Success**.

### Step 4 — Distributed Transit Gateway

*Reference: [Transit Gateway](https://vmware.github.io/vcf-networking-encyclopedia/vcenter/3b-transit_gateway/)*

NSX Manager → Networking → VPC Connectivity → **Transit Gateways** → Add:

| Field | Value |
|---|---|
| Name | `acme-poc-dtgw` |
| Connection type | **Distributed VLAN Connection** |
| External connection | from step 3 |
| External IP block | `acme-poc-ipblock-external` |
| Private transit gateway IP block | `acme-poc-ipblock-tgw` (required for VKS) |
| VNA cluster | `acme-poc-vna01` |
| Default outbound NAT | **Enabled** |

**Check:** the transit gateway shows **Success**, and a VPC connectivity profile has been created automatically. Open the profile and confirm **N-S services** is enabled (needed for the load balancer) and **Default Outbound NAT** is enabled. The Supervisor wizard fails with *"Auto SNAT must be enabled for VPC Connectivity Profile"* if NAT is off.

### Step 5 — VPC and a test VM

*Reference: [VPC Gateway](https://vmware.github.io/vcf-networking-encyclopedia/vcenter/1a-vpc_gateway/) · [VPC Subnet](https://vmware.github.io/vcf-networking-encyclopedia/vcenter/1b-vpc_subnet/) · [NAT](https://vmware.github.io/vcf-networking-encyclopedia/vcenter/1c-vpc_nat/) · [DHCP](https://vmware.github.io/vcf-networking-encyclopedia/vcenter/1d-vpc_DHCP/)*

1. NSX Manager → Networking → **VPCs** → Add VPC `acme-poc-vpc01` in the `default` project, using the connectivity profile from step 4. DHCP: enabled (served by the VNA).
2. Add a **private** subnet, for example a `/24`.
3. Deploy a small test VM on that subnet in vCenter.

**Check:** the VPC and subnet show **Realized**, and a `100.64.x.x` service subnet appears automatically (leave it alone). The test VM gets a DHCP address and can browse out through NAT. In NSX Manager, **Traceflow** shows the path if not.

> Do not continue until steps 2–5 are all green. A half-built VPC makes Supervisor enablement fail in confusing ways.

### Step 6 — Enable the Supervisor on the VPC

*Reference: [Deploy Supervisor with DTGW + VNA](https://vmware.github.io/vcf-networking-encyclopedia/supervisor/2b2-deploy-DTGW_VNA/)*

vCenter → **Supervisor Management** → **Get Started** (the *Activate a Supervisor* wizard). The pages, in order, are below. Screenshots of each page are in the encyclopedia's [Deploy Supervisor](https://vmware.github.io/vcf-networking-encyclopedia/supervisor/2c1-deploy-supervisor/) walkthrough.

**1. vCenter Server and Network:** select the vCenter and the network stack **VCF Networking with VPC (recommended)**.

**2. Supervisor location:** **Cluster Deployment**; select the vSphere cluster. Choose HA (3 control-plane VMs) for the PoC.

**3. Storage:** the Supervisor storage policy.

**4. Management Network:** how the Supervisor control-plane VMs talk to vCenter. These addresses sit on your existing management network, not in NSX.

| Field | Value |
|---|---|
| IP Assignment Mode | Static |
| Network | VM management port group |
| IP Addresses | The **5 consecutive IPs** as a range, for example `10.0.0.85-10.0.0.89` |
| Subnet Mask, Gateway | of the management network |
| DNS Server(s), DNS Search Domain(s), NTP Server(s) | your existing servers |

**5. Workload Network:** where the Supervisor's own VPC and the namespaces' VPCs get their addresses. Most fields are **filled in automatically** from the NSX objects built in steps 3–4. You only choose or type the last four.

| Field | What it is | Value |
|---|---|---|
| NSX Project | The NSX project holding the transit gateway | `Default` (pre-filled) |
| VPC Connectivity Profile | Links the Supervisor to the DTGW, the VNA and outbound NAT. Created automatically in step 4. | `Default VPC Connectivity Profile` (pre-filled) |
| External IP Blocks | **Read-only.** Shows the external block from step 3, the source of load-balancer IPs (Supervisor API, VKS APIs, `LoadBalancer` services) and NAT addresses. | Check it shows your external range |
| Private (Transit Gateway) IP Blocks | **Read-only.** Shows the private /16 from step 3. | Check it shows your /16 |
| Private (VPC) CIDRs | **You type this.** Range for the namespaces' private subnets, including VKS cluster nodes. Up to 5 CIDRs. | The Private (VPC) CIDR from section 1.2, e.g. `172.30.0.0/16` |
| Service CIDR | **You type this.** Internal Kubernetes services of the Supervisor. | From section 1.2, e.g. `172.29.0.0/16` |
| DNS Server(s), NTP Server(s) | For workloads. These are the only fields not pre-filled. | Your existing servers |

There is **no load balancer choice** on this page. With the DTGW model the load balancer is always the NSX load balancer on the VNA, via the connectivity profile.

**6. Advanced Settings:** Supervisor control plane size **Small** for the PoC.

**7. Ready to complete:** review, then **Finish**.

Finish. Deployment takes about 30–60 minutes.

**Check:**
- The Supervisor's **Config Status** is **Running**.
- 3 Supervisor control-plane VMs are powered on.
- The Supervisor shows a **control plane IP** from the external range. Browse to `https://<that IP>`; the Supervisor download page should load.

If the control plane IP never becomes reachable, check that the VNA cluster shows **Success** and that the router has the external subnet on the VLAN.

### Step 7 — VKS content and namespace

1. **Kubernetes releases:** confirm the Supervisor has a content library of VKS images (subscribed to Broadcom online, or the local library for air-gapped sites, see section 5). The library should show synced items.
2. **VKS service:** Supervisor → Services: **vSphere Kubernetes Service** is listed and **Configured**.
3. **Namespace:** Supervisor Management → Namespaces → **New Namespace** `acme-poc-ns01` on this Supervisor, then add:
   - **Permissions:** the PoC users or group, with Edit
   - **Storage:** the storage policy
   - **VM classes:** for example `best-effort-small` and `best-effort-medium`
   - **Content library:** the VKS release library

**Check:** the namespace shows **Running**, and its network has been created in the VPC (visible in NSX Manager → Networking → VPCs).

### Step 8 — Create a test VKS cluster

*Reference: [Deploy a Kubernetes cluster from the vCenter UI](https://vmware.github.io/vcf-networking-encyclopedia/supervisor/2e1-deployment-k8s/) · [from the CLI](https://vmware.github.io/vcf-networking-encyclopedia/supervisor/2e2-deployment-k8s/)*

From the jump host, log in to the Supervisor with `kubectl` (vSphere plugin or `vcf` CLI, from the Supervisor's control plane IP page). Apply a cluster YAML that defines 1 control-plane node and 2 workers, using the default class and the latest Kubernetes release offered. With VCF Automation, the cluster can be created from its interface instead.

**Check:**
- The cluster shows **Ready** in vCenter (namespace → Kubernetes clusters).
- Its API address is an IP from the external range.
- Its nodes have addresses from the Private (VPC) CIDR.
- A sample application published with a `LoadBalancer` service gets an external IP and is reachable from your network.

### Build checklist

```
[ ] VCF at 9.1.2; hosts Success; vSAN healthy
[ ] VNA cluster: 2 nodes Success
[ ] External connection (Distributed VLAN); external block (External) + TGW block (/16, Private)
[ ] DTGW Success: VNA cluster set, default outbound NAT on
[ ] VPC + private subnet Realized; test VM gets DHCP and reaches out
[ ] Supervisor Running; control plane IP reachable from your network
[ ] VKS service Configured; content library synced
[ ] Namespace created with permissions, storage, VM classes
[ ] Test VKS cluster Ready; LoadBalancer service reachable
```

---

## Sources

- [VCF Networking Encyclopedia](https://vmware.github.io/vcf-networking-encyclopedia/) (VMware GitHub; vCenter network services and Supervisor sections)

- [VCF 9.1.2 Release Notes](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/release-notes/vmware-cloud-foundation-9-1-2-0-release-notes.html) · [9.1.2 Bill of Materials](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/release-notes/vmware-cloud-foundation-9-1-2-0-release-notes/vmware-cloud-foundation-9-1-2-0-bill-of-material.html)
- [VKS Components (9.1)](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/managing-vsphere-kubernetes-service/running-tkg-service-clusters/tkg-service-components.html) · [Install Regional Harbor through VCF Automation](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/using-harbor-as-vcf-service/using-harbor-as-a-vcf-service/install-harbor-through-vcf-automation.html)
- [What's New — NSX (VCF 9.1)](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/release-notes/vmware-cloud-foundation-9-1-0-0-release-notes/what-s-new/whats-new-nsx.html)
- [NSX Virtual Network Appliance Cluster Models (VCF 9.1)](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/design/vmware-cloud-foundation-concepts/nsx-virtual-network-appliance-cluster-models.html)
- [Simplify Workload Connectivity with VCF 9.1 (Broadcom blog)](https://blogs.vmware.com/cloud-foundation/2026/05/05/simplify-workload-connectivity-and-enhance-network-scale-and-performance-with-vcf-9-1/)
- [Broadcom Ports Tool](https://ports.broadcom.com/)
