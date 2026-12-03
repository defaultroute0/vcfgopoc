# VCF 9.1 PoC — VKS on NSX VPC (Distributed Transit Gateway + VNA)

> **About this guide:** PoC guidance for **VCF 9.1.2** · Last verified: **4 December 2026**
>
> "We" means the PoC team. For production designs, Broadcom TechDocs is the authoritative reference. Anything marked **Field tip** comes from field experience or community posts rather than the official documentation.

**Purpose:** Part 1 lists what your teams need to have ready. Part 2 is the manual build, done in the vSphere Client (vCenter) with no scripts. Together they cover adding **NSX VPC networking with a Distributed Transit Gateway (DTGW) and Virtual Network Appliance (VNA)** to an existing VCF 9.1 environment, then enabling the Supervisor and running **vSphere Kubernetes Service (VKS)** on it.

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

- The **Distributed Transit Gateway** routes inside every ESXi host, with no Edge VMs.
- The **VNA** (Virtual Network Appliance) is a pair of small NSX VMs that provide the stateful services: NAT, DHCP and load balancing.

1. In vCenter, run **Setup Network Connectivity**: external VLAN, IP blocks, Distributed Transit Gateway and a 2-node VNA cluster.
2. Check the VPC connectivity profile and test with a VPC and a VM.
3. Enable the Supervisor on the VPC.
4. Create a namespace and a test VKS cluster.

The detailed steps are in [Part 2](#part-2--poc-build-manual), all done in the vSphere Client.

---

# Part 1 — Prerequisites

---

## 1. Network team

### 1.1 One external VLAN and subnet (new)

This is the only new VLAN. It connects the VPCs to your network.

| Item | What we need | Example |
|---|---|---|
| VLAN ID | A new, unused VLAN | `200` |
| Subnet | **A /24 is recommended.** Routable from your corporate network. | `10.10.200.0/24` |
| Gateway | An IP on your router or switch (the VLAN interface, or SVI) in this subnet | `10.10.200.1` |
| Range for NSX | The rest of the subnet reserved for NSX. **No DHCP server on this VLAN and no other devices in this range.** | `10.10.200.10 – .254` |
| Trunking | Tagged on the uplinks of **every ESXi host** in the cluster | |
| L2 | The same VLAN (Layer 2) on every host that runs VPC workloads. Clusters spread across racks with Layer 3 between them are not supported in this model. | |
| MTU | 1500 is fine | |

**What the addresses are used for:** the Supervisor API, the API of each VKS cluster, each Kubernetes `LoadBalancer` service, and the outbound NAT address of each VPC and namespace. A /24 is comfortable for a POC. For production, size it for (clusters + load-balanced services + namespaces) and leave room to grow.

### 1.2 Private address ranges (not routed on your network)

These are used only inside NSX and Kubernetes. They must be unique: they must not overlap any network that the Supervisor or workloads need to reach (including your corporate ranges).

| Range | Size | Example | Purpose |
|---|---|---|---|
| Private transit gateway block | **/16 recommended** | `172.31.0.0/16` | Set on the transit gateway. Used for private subnets shared across VPCs. PoC guidance: use a /16. A /24 has caused VKS deployment to fail. |
| Private (VPC) CIDR | **/16 or larger (required by Broadcom)** | `172.30.0.0/16` | Entered in the Supervisor wizard. The vSphere namespaces' VPCs, and so the **VKS cluster nodes**, get their subnets from this range. |
| VNA service range | /16 | `100.64.0.0/16` | NSX uses addresses from this range internally for the VNA. Confirm you **do not use 100.64.0.0/16** anywhere the workloads need to reach. |
| Supervisor service CIDR | /16 (example) | `172.29.0.0/16` | Entered in the Supervisor wizard. Internal Kubernetes services of the Supervisor. |
| Pod and service ranges inside VKS clusters | per cluster | defaults `192.168.0.0/16` and `10.96.0.0/12` | **Must not overlap** your external subnet or any network the pods need to reach. If they do, set different ranges in each cluster's YAML. |

### 1.3 Addresses on the existing management network

On the existing VM management network (where vCenter and NSX Manager sit):

| Item | Count | Notes |
|---|---|---|
| VNA nodes | 2 static IPs | One per VNA node |
| Supervisor control plane | **5 consecutive static IPs** | 3 control-plane VMs, 1 floating IP, 1 spare used during upgrades |

### 1.4 Host overlay (check only)

VKS cluster nodes use private VPC subnets, which run on the NSX overlay between hosts, so **host TEPs are required** for this design.

- If host TEPs were configured when VCF was installed, nothing more is needed. We will confirm this on the day.
- If they were not: we need a **TEP VLAN** with at least 2 IPs per host plus spares (DHCP or a static range), and an **MTU of at least 1600 (1700+ recommended, 9000 preferred)** end to end on that VLAN.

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
| External range (outbound NAT) | Internet: `projects.packages.broadcom.com`, and the VKS content library subscription URL (we confirm the exact URL for your version before the build) | TCP 443 | Kubernetes images and add-ons (see section 5) |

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

The VCF licence covers NSX VPC, the VNA and VKS. The NSX load balancer on the VNA needs no separate licence; Avi would. Confirm with your Broadcom account team if unsure.

---

## 5. Internet access or air-gapped?

VKS needs Kubernetes images and add-on packages. Tell us which applies:

- **Internet access (simplest):** outbound HTTPS from the external range and the management network to Broadcom's content library and registry (section 3). A proxy can be used; give us its address and any certificate.
- **No internet:** we need a **local container registry** (for example Harbor) and a **local content library** loaded with the VKS images. Plan an extra day for this.

---

## 6. Registry, add-ons and VCF Automation

**For this PoC** the Supervisor and VKS run **without VCF Automation (VCFA) and without a Harbor registry**. This has been validated in PoC lab testing for:
- Supervisor on VPC
- VKS clusters
- VKS upgrades
- Supervisor Services such as Argo CD, added in vCenter from their YAML service definitions

**For production**, the registry and VCFA choice is part of the design we agree with you. The three options are:

| Option | What you get | What it needs |
|---|---|---|
| **No VCFA, no Harbor** (PoC default) | Supervisor, VKS clusters, VKS upgrades, and Supervisor Services added from YAML (for example Argo CD) | Internet access from the Supervisor (section 5), or offline content |
| **No VCFA, Harbor as a Supervisor Service** ([Broadcom doc](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/using-harbor-as-vcf-service/installing-and-configuring-harbor-and-contour/deploy-harbor-supervisor-service-in-vvf-without-vcfa.html)) | All of the above, plus a private registry for your own images, published on a load-balancer IP from the external range. | vCenter and Supervisor 9.1+; Harbor package 2.14.2+; Software Depot endpoint configured in vCenter; Supervisor internet access; VKS 3.6.1+ |
| **With VCFA (Regional Harbor)** | VCFA self-service (organizations, projects, namespaces) and the VCF services catalogue | Capacity and DNS for VCFA. Regional Harbor load-balancer IPs must be *"routable from every Supervisor and VKS cluster in the region"*. |

**Decision needed:** VCFA now, later, or not at all? Do you need a private registry for your own images?

---

## 7. Decisions for you

| Decision | Our recommendation |
|---|---|
| Number of VNA nodes | **2** (active/standby). With 1 node, a failure stops NAT, DHCP and load balancing. |
| VNA size | Sized by **number of VPCs**. By default every vSphere namespace gets its own VPC, and the Supervisor creates its own system VPCs (a System VPC and a Supervisor Services VPC). With 2 nodes: **Medium = up to 10 VPCs** (about 8 namespaces), Large = 40, X-Large = 80 ([VCF Networking Encyclopedia](https://vmware.github.io/vcf-networking-encyclopedia/supervisor/2b2-deploy-DTGW_VNA/)). **Medium for the PoC.** Moving existing VPCs to a different VNA cluster is disruptive, so size it up front. |
| Default outbound NAT | **On.** Workloads reach your network and the internet through one shared address from the external range. |
| VCF Automation and registry | See section 6. Our PoC default is no VCFA and no Harbor. A Supervisor on VPC can be added to VCF Automation "All Apps" later; a Supervisor on VDS networking cannot. |
| Version | Patch to **9.1.2** before we start. When patching from 9.1.0 or 9.1.1, Broadcom's notes say **do not use "Upgrade All"** in VCF Operations; patch the fleet lifecycle component first. |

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
vSphere cluster name ........ ____
Mgmt prefix / gateway / port group .. ____ / ____ / ____
VNA form factor ............. ____
VKS pod / service CIDR (if not default) .. ____ / ____
```

## Checklist

```
Network
[ ] External VLAN trunked to every host; gateway configured; NSX range reserved (no DHCP)
[ ] External subnet routable from corporate network
[ ] Private TGW /16, Private (VPC) CIDR and service CIDR allocated, none overlapping
[ ] 100.64.0.0/16 confirmed unused
[ ] VKS pod range (default 192.168.0.0/16) does not overlap the external subnet or your networks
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

Done by our engineer with your administrators, in the **vSphere Client**. Example names use the `acme-poc` prefix and the example values from Part 1; substitute the values you sent.

**Allow:** about half a day for steps 1–4 and a further half day for steps 5–7, plus content download time.

### Step 1 — Confirm the starting point

- VCF is at **9.1.2** (VCF Operations → Fleet Management → Lifecycle).
- vCenter → the vSphere cluster → **Configure → Networking**: the hosts are prepared for NSX, with host TEPs configured if VPC overlay is used.
- vSAN health is green, and the storage policy for the Supervisor exists.
- The external VLAN is trunked to every host in the cluster.

All steps are done in the **vSphere Client (vCenter)**; NSX Manager is not needed for the build (only for troubleshooting with Traceflow). Broadcom documents the same objects in NSX Manager (System → Fabric → VNA Clusters; Networking → VPC Connectivity → Transit Gateways); use that only as a fallback. Labels below are quoted from Broadcom's 9.1 vCenter docs and the VCF Networking Encyclopedia; they can differ slightly between builds.

### Step 2 — Set up network connectivity (DTGW + VNA) in vCenter

*Reference: Broadcom [Configure the Distributed Transit Gateway](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/vsphere-supervisor-installation-and-configuration/supervisor-networking-with-virtual-private-clouds/nsx-vpc-workflow-for-supervisor/configure-the-distributed-transit-gateway.html) · Encyclopedia [VNA](https://vmware.github.io/vcf-networking-encyclopedia/vcenter/2b-vna/) · [External Connection](https://vmware.github.io/vcf-networking-encyclopedia/vcenter/3a-external_connection/) · [IP Blocks](https://vmware.github.io/vcf-networking-encyclopedia/vcenter/3c-ip_block/) · [Transit Gateway](https://vmware.github.io/vcf-networking-encyclopedia/vcenter/3b-transit_gateway/)*

One wizard creates the external connection, the IP blocks, the Distributed Transit Gateway and the VNA cluster.

1. vSphere Client → select the **vCenter** object → **Networks** tab → **Transit Gateways** → **Setup Network Connectivity**.
2. **Gateway Type:** **Distributed Connection** → Next. Confirm the networking prerequisites checklist → **Continue**.
3. **External network connectivity:**

   | Field | Value |
   |---|---|
   | VLAN ID | the external VLAN, e.g. `200` |
   | Gateway CIDR IPv4 Address | your router's IP on that VLAN, e.g. `10.10.200.1/24` |

4. **On the same page, IP blocks** (Name, Visibility, CIDRs/Ranges, Excluded IP Ranges):

   | Block | Visibility | CIDRs/Ranges | Excluded IP Ranges |
   |---|---|---|---|
   | External IP Block, e.g. `acme-poc-ipblock-external` | **External** | the external subnet, e.g. `10.10.200.0/24` | the router and anything else on the VLAN outside the NSX range, e.g. `10.10.200.1-10.10.200.9` |
   | Private - Transit Gateway IP Block, e.g. `acme-poc-ipblock-tgw` | **Private** | the private /16, e.g. `172.31.0.0/16` | — |

5. **VPC services — the VNA cluster:**
   - Enter a cluster name, e.g. `acme-poc-vna01`, and select a form factor: **Medium** for the PoC (section 7).
   - **ADD** node 1:

     | Field | Value |
     |---|---|
     | Node name | `vna-01.example.com` |
     | Cluster | the vSphere cluster (resource pool and datastore optional; use the vSAN datastore) |
     | IP Address Type | IPv4 Only |
     | IP Assignment | **Static**: IP, prefix and gateway on the management network |
     | Port Group | VM management port group |

   - **APPLY**, then add node 2 the same way (`vna-02.example.com`, its own IP).
6. **NEXT** → review → **DEPLOY**.

**Check:**
- In vCenter, both VNA VMs are powered on.
- vCenter object → **Configure → Networking → VNA Clusters**: both nodes show **Success**. With 2 nodes, high availability is active/standby.
- **Networks → Transit Gateways**: the new transit gateway shows **Distributed** and is successful.

> **Field tip — alternative order.** Deploy the VNA cluster on its own first (vCenter object → **Configure → Networking → VNA Clusters → Add Cluster**). Then attach it in the connectivity profile (step 3). Use this if the transit gateway already exists, for example when the external VLAN and Day 0 IP block were entered when VCF was deployed.

### Step 3 — Check the VPC connectivity profile

*Reference: Broadcom [Configure Connectivity Profiles](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/building-your-private-cloud-infrastructure/managing-virtual-private-clouds-in-vcenter/configure-connectivity-profile.html)*

The Supervisor uses the default connectivity profile, and it must point at the VNA.

1. vSphere Client → **Networks** → the **Virtual Private Clouds** folder in the datacenter → **Configure → Settings → Connectivity Profiles** → edit the default profile.
2. Confirm or set:

   | Field | Value |
   |---|---|
   | Transit Gateway | the distributed transit gateway from step 2 |
   | External IP Blocks | `acme-poc-ipblock-external` |
   | Private-Transit Gateway IP Blocks | `acme-poc-ipblock-tgw` |
   | Edge Cluster (under *VPC Service Gateway Configurations*) | the **VNA cluster** `acme-poc-vna01` |
   | N-S Services | **On**: north–south services, i.e. NAT and load balancing towards your network |
   | Default Outbound NAT | **On** (only available when N-S Services is on) |
   | Auto SNAT IP Block | `acme-poc-ipblock-external` |

3. Save.

If Default Outbound NAT is off, the Supervisor wizard later fails with *"Auto SNAT must be enabled for VPC Connectivity Profile"*.

> **Field tip — split the external block if you will add VCF Automation later.** Enabling the Supervisor can reserve the **whole** external block, so VCF Automation can later fail with no free IPs. To prevent this, before step 5 go to **Virtual Private Clouds → Configure → Settings → IP Blocks**, click **⋮** on the external block, and split it (e.g. a /24 into four /26s). Keep the router and other excluded addresses excluded, and select only the /26 meant for the Supervisor in the connectivity profile.

### Step 4 — VPC and a test VM

*Reference: Broadcom [Create a VPC in vCenter](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/building-your-private-cloud-infrastructure/managing-virtual-private-clouds-in-vcenter/add-a-virtual-private-cloud-in-vcenter.html) · [Add a VPC Subnet in vCenter](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/building-your-private-cloud-infrastructure/managing-virtual-private-clouds-in-vcenter/add-a-vpc-subnet-in-vcenter.html) · Encyclopedia [VPC Gateway](https://vmware.github.io/vcf-networking-encyclopedia/vcenter/1a-vpc_gateway/) · [VPC Subnet](https://vmware.github.io/vcf-networking-encyclopedia/vcenter/1b-vpc_subnet/) · [NAT](https://vmware.github.io/vcf-networking-encyclopedia/vcenter/1c-vpc_nat/) · [DHCP](https://vmware.github.io/vcf-networking-encyclopedia/vcenter/1d-vpc_DHCP/)*

This test VPC proves the network path before the Supervisor goes on it. Delete it afterwards if you like.

1. **Networks** → **Virtual Private Clouds** folder → **Actions → New VPC**:
   - Name: `acme-poc-test-vpc`
   - Private- VPC IP CIDRs: e.g. `10.200.0.0/16` (can overlap other VPCs)
   - Connectivity Profile: the default profile from step 3
   - Save.
2. Right-click the VPC → **Actions → New Subnet**:
   - Name: `test-subnet`
   - VLAN Extension: **No**
   - Access Mode: **Private VPC**
   - Auto allocate Subnet CIDR, Subnet Size `256` (a /24)
   - Advanced: VPC Gateway Connectivity **on**, DHCP Config **DHCP Server**
   - Next → Finish.
3. Deploy a small test VM on `test-subnet`.

**Check:**
- The test VM gets a DHCP address and can reach your network and the internet through NAT.
- If it can't, use **Traceflow** in NSX Manager, the one place NSX Manager is useful here.

> Do not continue until steps 2–4 are all green. A half-built VPC setup makes Supervisor enablement fail in confusing ways.

### Step 5 — Enable the Supervisor on the VPC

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

**5. Workload Network:** where the Supervisor's own VPC and the namespaces' VPCs get their addresses. Most fields are **filled in automatically** from the objects built in steps 2–3. DNS and NTP are empty and must be entered. Private (VPC) CIDRs and Service CIDR come with default values: **replace them** with your ranges from section 1.2.

| Field | What it is | Value |
|---|---|---|
| NSX Project | The NSX project holding the transit gateway | `Default` (pre-filled) |
| VPC Connectivity Profile | Links the Supervisor to the DTGW, the VNA and outbound NAT. Checked in step 3. | `Default VPC Connectivity Profile` (pre-filled) |
| External IP Blocks | **Pre-filled.** Shows the external block from step 2, the source of load-balancer IPs (Supervisor API, VKS APIs, `LoadBalancer` services) and NAT addresses. | Check it shows your external range |
| Private (Transit Gateway) IP Blocks | **Pre-filled.** Shows the private /16 from step 2. | Check it shows your /16 |
| Private (VPC) CIDRs | **Pre-filled with a default; overwrite it.** Range for the namespaces' private subnets, including VKS cluster nodes. Up to 5 CIDRs. | The Private (VPC) CIDR from section 1.2, e.g. `172.30.0.0/16` |
| Service CIDR | **Pre-filled with a default; overwrite it.** Internal Kubernetes services of the Supervisor. | From section 1.2, e.g. `172.29.0.0/16` |
| DNS Server(s), NTP Server(s) | For workloads. Empty; enter them. | Your existing servers |

You do not configure a load balancer on this page. Without Avi, the Supervisor uses the NSX load balancer on the VNA, set through the connectivity profile.

**6. Advanced Settings:** Supervisor control plane size **Small** for the PoC.

**7. Ready to complete:** review, then **Finish**.

Deployment takes about 30–60 minutes.

**Check:**
- The Supervisor's **Config Status** is **Running**.
- 3 Supervisor control-plane VMs are powered on.
- The Supervisor shows a **control plane IP** from the external range. Browse to `https://<that IP>`; the Supervisor download page should load.

If the control plane IP never becomes reachable, check that the VNA cluster shows **Success** and that the router has the external subnet on the VLAN.

### Step 6 — VKS content and namespace

1. **Kubernetes releases:** confirm the Supervisor has a content library of VKS images (subscribed to Broadcom online, or the local library for air-gapped sites, see section 5). The library should show synced items.
2. **VKS service:** Supervisor → Services: **vSphere Kubernetes Service** is listed and **Configured**.
3. **Namespace:** Supervisor Management → Namespaces → **New Namespace** `acme-poc-ns01` on this Supervisor, then add:
   - **Permissions:** the PoC users or group, with Edit
   - **Storage:** the storage policy
   - **VM classes:** for example `best-effort-small` and `best-effort-medium`
   - **Content library:** the VKS release library, if your build asks for it at namespace level (otherwise it is set on the Supervisor)

**Check:** the namespace shows **Running**, and its network has been created in the VPC (visible in vCenter → Networks → Virtual Private Clouds).

### Step 7 — Create a test VKS cluster

*Reference: [Deploy a Kubernetes cluster from the vCenter UI](https://vmware.github.io/vcf-networking-encyclopedia/supervisor/2e1-deployment-k8s/) · [from the CLI](https://vmware.github.io/vcf-networking-encyclopedia/supervisor/2e2-deployment-k8s/)*

From the jump host, log in to the Supervisor with `kubectl` (vSphere plugin or `vcf` CLI, from the Supervisor's control plane IP page, see step 5). Apply a cluster YAML that defines 1 control-plane node and 2 workers, using the default class and the latest Kubernetes release offered. With VCF Automation, the cluster can be created from its interface instead.

**Check:**
- The cluster shows **Ready** in vCenter (namespace → Kubernetes clusters).
- Its API address is an IP from the external range.
- Its nodes have addresses from the Private (VPC) CIDR.
- A sample application published with a `LoadBalancer` service gets an external IP and is reachable from your network.

### Build checklist

```
[ ] VCF at 9.1.2; hosts Success; vSAN healthy
[ ] Setup Network Connectivity done: DTGW, external block (External), TGW block (/16, Private)
[ ] VNA cluster: 2 nodes Success
[ ] Connectivity profile: VNA cluster, N-S Services on, Default Outbound NAT on
[ ] Test VPC + subnet; test VM gets DHCP and reaches out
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
- Community (field tips): [William Lam — Optimized workflow for DTGW with VNA (VCF 9.1)](https://williamlam.com/2026/08/vcf-9-1-quick-tip-optimized-workflow-for-configuring-distributed-transit-gateway-dtgw-with-nsx-virtual-network-appliance-vna.html)
- [Simplify Workload Connectivity with VCF 9.1 (Broadcom blog)](https://blogs.vmware.com/cloud-foundation/2026/05/05/simplify-workload-connectivity-and-enhance-network-scale-and-performance-with-vcf-9-1/)
- [Broadcom Ports Tool](https://ports.broadcom.com/)
