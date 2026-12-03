# VMware Cloud Foundation 9.1 — PoC Prerequisites

> **About this guide:** PoC guidance for **VCF 9.1.2** · Last verified: **4 December 2026**
>
> "We" means the PoC team. For production designs, Broadcom TechDocs is the authoritative reference. Anything marked **Field tip** comes from field experience or community posts rather than the official documentation.

Everything that must be in place **before** deploying a VMware Cloud Foundation (**VCF**) 9.1 Proof of Concept (PoC).

> **Version:** written for **VCF 9.1.2** (GA 24 November 2026). Deploy a new PoC directly at 9.1.2 with **VCF Installer 9.1.2 or later** (build 25936686). Broadcom's advice for every 9.1.x release: *"Use the latest available binaries for components when you deploy, upgrade, or patch."*

> **Kubernetes (VKS) on NSX VPC** with a Distributed Transit Gateway and Virtual Network Appliance is covered separately in **[VCF 9.1 PoC — VKS on NSX VPC](vcf-9.1-vks-dtgw-vna-poc.md)**.

> Tables marked **`TBA`** are worksheets for **you to complete** with your environment's values before the PoC begins.

> **What's new in 9.1:** several management appliances that used to be separate are now consolidated into one new containerised **VCF Management Services** cluster, and a **centralised VCF License Server** is added. The Management Services cluster (Section 1) needs IP addresses, DNS names and capacity reserved up front — plan it from the start.

## Contents

1. [VCF Management Services](#1-vcf-management-services)
2. [Internet and Proxy](#2-internet-and-proxy)
3. [VLANs](#3-vlans)
4. [MTU / Jumbo Frames](#4-mtu--jumbo-frames)
5. [Dynamic Routing (BGP)](#5-dynamic-routing-bgp)
6. [DNS Records](#6-dns-records)
7. [DNS and NTP Servers](#7-dns-and-ntp-servers)
8. [Management Hosts (ESX)](#8-management-hosts-esx)
9. [Storage](#9-storage)
10. [Licensing](#10-licensing)
11. [Firewall — Ports and URLs](#11-firewall--ports-and-urls)
12. [Software and Depot](#12-software-and-depot)
13. [Certificates](#13-certificates)
14. [Jump Host](#14-jump-host)
15. [Naming Standard](#15-naming-standard)
16. [Passwords](#16-passwords)
17. [Already on 9.1.0 or 9.1.1?](#already-on-910-or-911)

---

## 1. VCF Management Services

A cluster of small virtual appliances on the management domain that runs VCF's lifecycle and platform services (Fleet Lifecycle, SDDC Lifecycle, the Identity Broker that provides single sign-on, and so on). It is **mandatory** in 9.1 and is built during deployment, so reserve its addresses, names and capacity now.

**Capacity to plan for:** take the figures from Broadcom's **VCF 9.1.2 Planning and Preparation Workbook**. 9.1.1 reduced the Management Services footprint (*"now require less compute and memory resources for all deployment sizes"*), and the Installer now **defaults to the Small deployment size** (previously Medium). Figures from 9.1.0-era guides overstate what you need. Size your management hosts for it alongside the other management appliances.

**Addresses and names to reserve:**

| Item | Requirement |
|---|---|
| IP addresses (worker nodes) | **12 minimum** (a `/28` block); **30 recommended** (a `/27`) |
| Internal cluster network | Defaults to `198.18.0.0/15` — **must not overlap** your network. If it does, the only alternatives are `240.0.0.0/15` or `250.0.0.0/15`, selectable in the Installer. |
| Service names (FQDNs) | **4 required**, all lowercase, on IPs **outside** the worker-node block: *services runtime, fleet, instance, identity broker*. The centralised **License Server** is a separate appliance with its own FQDN (see Section 10). |

*FQDN = Fully Qualified Domain Name, e.g. `vcf-runtime.example.com`.*

---

## 2. Internet and Proxy

VCF needs internet access — directly or through a proxy — to download software during installation and for ongoing updates (used by the VCF Installer, SDDC Manager and VCF Operations). **If there is no internet**, use an offline depot instead (Section 12) and plan for it early.

A **proxy** is supported. Configure the same proxy in two places: the **VCF Installer** (initial build) and **SDDC Manager / VCF Operations** (ongoing downloads). Points to note:

- Plan for **no authentication or Basic authentication**. Proxies that enforce NTLM or Kerberos only cause failures (HTTP 407).
- Add the Management Services worker-node IP range to the proxy's allow or bypass rules.
- If the proxy inspects SSL traffic, load its root certificate into the VCF Installer's trust store.

| Proxy setting | Value |
|---|---|
| Host : Port | TBA |
| Authentication (none, or username + password) | TBA |
| Addresses to bypass (internal subnets, depot) | TBA |

---

## 3. VLANs

Provision **new, unused VLANs** to avoid IP clashes and leave room to grow.

> **Which VLANs you need depends on the NSX network model.** Agree it before ordering VLANs:
> - **Centralised (NSX Edge + Tier-0 + BGP):** all rows below, including Edge TEP and the two BGP peer links. Needed for dynamic routing or EVPN.
> - **Distributed Transit Gateway + VNA (new in 9.1):** no Edge TEP, no BGP peer links and no BGP (Section 5). Add instead **one external VLAN** for the VPCs. See [VKS on NSX VPC](vcf-9.1-vks-dtgw-vna-poc.md) section 1.
> - **VLAN-backed VPC (new in 9.1.1, Installer option):** no overlay, so no Host or Edge TEP VLANs. Limits: no private VPC subnets, and no NAT or VPN services. Confirm the external VLAN needs with the deployment team.
>
> For an easy-to-follow explanation of the two VPC designs (central transit gateway with Edges, or distributed transit gateway with VNA), see the [VCF Networking Encyclopedia](https://vmware.github.io/vcf-networking-encyclopedia/vcenter/). (*TEP = Tunnel End Point — the interfaces NSX, VMware's network-virtualisation layer, uses to carry virtual-network traffic.*)

| VLAN | ID | Purpose |
|---|---|---|
| ESXi Management | TBA | Physical host management |
| VM Management | TBA | Management VMs and all VCF Management Services addresses |
| vMotion | TBA | Live VM migration (needs jumbo frames) |
| vSAN | TBA | Only if vSAN is your storage (needs jumbo frames) |
| FC / VMFS | TBA | Only if standing up on Fibre Channel storage |
| NSX Host TEP | TBA | Host overlay networking (needs jumbo frames) |
| NSX Edge TEP | TBA | *Centralised model only.* Edge overlay networking (needs jumbo frames) |
| Edge BGP Peer Link 1 | TBA | *Centralised model only.* Point-to-point link, Edge uplink 1 to your router (BGP runs here) |
| Edge BGP Peer Link 2 | TBA | *Centralised model only.* Point-to-point link, Edge uplink 2 to your router (BGP runs here) |
| VPC External VLAN | TBA | *Distributed Transit Gateway + VNA model only.* One VLAN and routed subnet connecting the VPCs to your network |
| VPC External Block | N/A (IP range) | External IP range for NSX VPC networking; routable |
| VPC Transit Gateway Block | N/A (IP range) | Private transit-gateway subnets. **Use a /16** if you will run VKS on VPC (smaller blocks have caused VKS deployment failures) |

> **NSX Host TEP IP pool:** size it at **2 IPs per host** — double the vMotion/vSAN ranges. Use a **static IP pool** or DHCP; a static pool is easier to control. Under-sizing the TEP pool is one of the most common bring-up failures.
>
> *VPC = Virtual Private Cloud — NSX's multi-tenant networking construct.*

---

## 4. MTU / Jumbo Frames

The hard minimum for the **NSX overlay (TEP) network is MTU 1600** (1700 recommended) — below this the Installer pre-check **blocks deployment**. **Jumbo frames (MTU 9000) are the recommendation** for vMotion, vSAN and both NSX TEP networks; set MTU **end-to-end across the physical switches to at least the VDS/overlay MTU** (give a small margin, e.g. 9216 on the switches for a 9000 host MTU, to absorb Geneve encapsulation overhead) so frames aren't fragmented. In short: **1600 minimum (blocks deployment below this), 1700 or more recommended, 9000 ideal.**

---

## 5. Dynamic Routing (BGP)

*Centralised (Edge + Tier-0) model only. Skip this section if you use the Distributed Transit Gateway + VNA model.*

NSX Edge nodes route traffic between the VCF virtual networks and the rest of your physical network. This needs a dynamic routing protocol — **BGP** (Border Gateway Protocol) is preferred. **If BGP is not available, tell the deployment team as early as possible.**

You will need to provide:

- 2 × IP addresses for the Edge nodes on **BGP Peer Link 1**
- 2 × IP addresses for the Edge nodes on **BGP Peer Link 2**
- 1 × **ASN** (Autonomous System Number) for VCF, plus **your router's ASN** and your router's peer IP on each link
- An **Edge TEP IP pool** (2 IPs per Edge node)
- The **BGP peering password**
- **BFD** (Bidirectional Forwarding Detection) enabled, for faster failover

---

## 6. DNS Records

Each item below needs **two DNS records**: a **forward (A) record** (name → IP) *and* a **reverse (PTR) record** (IP → name). Use **lowercase** names (capitals are rejected), assign each an IP from the management subnet, and make sure they resolve from both the ESXi Management and VM Management networks. The FQDNs shown are **examples** — substitute your own domain.

> **Warning — do not use a `.local` domain:** it is not supported for VCF Management Services FQDNs (Broadcom *Deploy VCF Management Services*), and VCF Automation fails to install in one (KB 413394). Use a normal domain (e.g. `example.com`, `lab.net`).

> **About the example IPs below.** The addresses are a **worked example only** — a sample **VM Management** subnet `10.0.0.0/24` (and **ESXi Management** `10.0.1.0/24`). **Substitute your own**; record your real values in a copy of these tables. Note how the **Management Services worker block** (`10.0.0.96/27` → usable `.97–.126` = 30 IPs, the recommended size; if you can only spare the 12-IP minimum, use `.113–.126` from that block) is reserved as a single block, and the **4 service FQDNs sit *outside* that block**.

**Core components**

| Appliance | Example FQDN | Network | Example IP *(yours = `TBA`)* |
|---|---|---|---|
| VCF Installer | `vcf-installer.example.com` | VM Management | `10.0.0.10` |
| SDDC Manager | `sddc-manager.example.com` | VM Management | `10.0.0.11` |
| vCenter | `vcenter-mgmt.example.com` | VM Management | `10.0.0.12` |
| NSX Manager VIP (Virtual IP) | `nsx-mgmt.example.com` | VM Management | `10.0.0.20` |
| NSX Manager 1 / 2 / 3 | `nsx-mgmt-01 / -02 / -03.example.com` | VM Management | `10.0.0.21 / .22 / .23` |
| NSX Edge Node 1 / 2 *(centralised model)* | `nsx-edge-01 / -02.example.com` | VM Management | `10.0.0.31 / .32` |
| VNA Node 1 / 2 *(DTGW + VNA model)* | `vna-01 / -02.example.com` | VM Management | `10.0.0.33 / .34` |
| VCF Operations — Primary / Replica / Data Node | `vcf-ops-01 / -02 / -03.example.com` | VM Management | `10.0.0.41 / .42 / .43` |
| VCF Operations — Collector | `vcf-ops-collector.example.com` | VM Management | `10.0.0.44` |
| VCF Automation | `vcf-automation.example.com` | VM Management | `10.0.0.45` |
| VCF Automation platform (services runtime) | `vcf-automation-platform.example.com` | VM Management | `10.0.0.46` |
| VCF Automation node IPs (exactly 5) | named automatically | VM Management | `10.0.0.80–.84` |
| VCF Operations for Networks — Platforms / Collector | `vcf-net-01…03 / vcf-net-collector.example.com` | VM Management | `10.0.0.51–.53 / .54` |
| Offline Depot (if used) | `vcf-depot.example.com` | VM Management | `10.0.0.60` |
| ESX Hosts 1–4 | `esx-01 … esx-04.example.com` | ESXi Management | `10.0.1.11–.14` |

**VCF Management Services (the new platform services)**

| Component | Example FQDN | Network | Example IP *(yours = `TBA`)* |
|---|---|---|---|
| VCF Services Runtime | `vcf-runtime.example.com` | VM Management | `10.0.0.70` |
| Fleet component | `vcf-fleet.example.com` | VM Management | `10.0.0.71` |
| Instance component | `vcf-instance.example.com` | VM Management | `10.0.0.72` |
| Identity Broker | `vcf-idb.example.com` | VM Management | `10.0.0.73` |
| License Server | `vcf-license.example.com` | VM Management | `10.0.0.74` |
| Log Management (installed after bring-up) | `vcf-logs.example.com` | VM Management | `10.0.0.75` |
| Runtime worker nodes (12–30 IPs) | named automatically | VM Management | **`10.0.0.96/27`** *(block; `.97–.126`)* |

> - **Worker nodes:** add a **reverse DNS zone** so every node IP gets a PTR; the **4 service FQDNs** sit on IPs **outside** the worker range (the License Server FQDN is separate).
> - **9.1 inputs:** the Installer takes Management Services (≥12 IPs) and VCF Automation (exactly 5 node IPs, plus 2 FQDNs: automation and platform) as **IP ranges**, not per-node FQDNs. VCF Operations and Operations for Networks are standalone appliances and each need DNS.
> - **Log management** now runs inside the Management Services cluster. It isn't deployed at bring-up; you install it afterwards from VCF Operations, and it needs **one lowercase FQDN plus an unused IP** (A + PTR) outside the worker-node range. Reserve them now.
> - **VCF Installer and SDDC Manager:** if the Installer appliance is converted into SDDC Manager, it keeps the SDDC Manager FQDN/IP and the separate Installer entry isn't needed.

---

## 7. DNS and NTP Servers

Provide **two DNS servers** and **two NTP (time) servers**, reachable from both the ESXi Management and VM Management networks, and hosted **outside** the VCF instance being deployed. **Accurate time is critical** — even small clock differences break sign-on, certificates and login tokens across VCF.

---

## 8. Management Hosts (ESX)

The physical ESX hosts that run the management domain — size and prepare them before commissioning. *(VMware renamed **ESXi** to **ESX** from VCF 9.0 onward; both names refer to the same hypervisor.)*

**Software:** install hosts with the ESX build from the Bill of Materials of the VCF release you deploy. For **9.1.2** that is **ESX 9.1.2.0 (build 25946735)**. For reference: 9.1.1 = 25714478, 9.1.0 = 25370933. Install **exactly** this build: commissioning fails on any other ESX build. **Stateless / Auto Deploy ESX is not supported** — hosts must be stateful installs.

**Per-host minimum hardware (PoC guidance — confirm against the 9.1.2 Planning and Preparation Workbook):**

| Resource | Minimum |
|---|---|
| CPU | **≥ 12 physical cores / 24 threads** |
| Memory | **≥ 128 GB RAM** |
| NICs | **≥ 1 × 10 GbE** (a single pNIC is supported); **25 GbE recommended**. Since **9.1.1**, a 1 GbE NIC can carry ESX management without the separate-switch layout 9.1.0 required. vSAN ESA needs **25 GbE** (10 GbE only on vSAN-ESA-AF-0 ReadyNodes). |
| Disks (vSAN ESA) | **1 × high-endurance boot device (128 GB or larger recommended; no USB/SD) + NVMe** for vSAN — NVMe is required; 3+ devices is a typical ReadyNode layout but **not a hard minimum** (see Storage) |

**Host count** depends on storage and topology: **vSAN = 3 minimum / 4 recommended**; FC (VMFS) and NFS v3: confirm the minimum in the workbook (Broadcom documents only the vSAN minimums). Confirm against Broadcom's *Planning and Preparation Workbook* for your chosen model.

**Per-host prep (before commissioning):**

1. Set the host **FQDN, domain, DNS servers and search domains** on the default TCP/IP stack — must match the forward/reverse DNS records exactly (**lowercase, no capitals**).
2. Set the **ESXi Management VLAN** on the *Management Network* port group, and the **VM Management VLAN** on the default *VM Network* port group (the Installer deploys vCenter there).
3. **Regenerate the host certificate** so it matches the new FQDN (`/sbin/generate-certificates`), then **reboot**.

---

## 9. Storage

Choose the **principal storage** for the management domain. VCF 9.1 supports three options for a new deployment:

| Principal storage | Notes | Min. hosts |
|---|---|---|
| **vSAN** | VMware's built-in storage; **9.1 defaults to vSAN ESA**, which needs **NVMe drives only** (certified for vSAN ESA), plus the vSAN VLAN and jumbo frames | 3 (4 rec.) |
| **Fibre Channel (VMFS)** | External FC SAN; one shared datastore presented to all management hosts; use redundant FC fabrics | 2 |
| **NFS v3** | External NAS; one shared export presented to all management hosts | 2 |

**iSCSI, SAS-attached storage, NFS 4.1, FCoE and NVMe-over-Fabrics are *supplemental* only** — usable for workloads, but **not** as the management domain's principal storage. Whichever array you choose must be on the **VCF 9.1 / vSphere 9 storage compatibility list (HCL = Hardware Compatibility List)**.

| Storage detail | Value |
|---|---|
| Principal storage type (vSAN / FC / NFS v3) | TBA |
| Array / NAS vendor and model | TBA |
| Connectivity (FC fabrics / NFS network / vSAN VLAN) | TBA |
| Datastore(s) or export shared to all management hosts | TBA |
| Multipathing policy (for block storage) | TBA |
| Usable capacity | TBA |

---

## 10. Licensing

VCF 9.1 centralises licensing in a dedicated **VCF License Server** appliance (a separate appliance installed alongside VCF Operations; **IPv4 only**; reserve its IP + FQDN — see Sections 1 and 6).

- New instances start in **evaluation mode**; apply licenses afterwards.
- **Register** the VCF Operations instance and the License Server with the **VCF Business Services console** (`vcf.broadcom.com`) to activate connected licensing.
- Supports multiple primary licenses and multiple Site IDs per vCenter; programmatic license APIs are available (including for disconnected/air-gapped sites).
- In **connected mode**, VCF 9.1 automates the previous manual 180-day licence refresh workflow: license usage data is sent to Broadcom every 24 hours, and updated license files are downloaded and applied automatically. In **disconnected mode**, the customer must still manually exchange usage and license files within the 180-day reporting cycle. In either mode, check in VCF Operations that usage reports succeed: licences are treated as expired if usage isn't reported within 180 days.

| Licensing detail | Value |
|---|---|
| Mode (connected / disconnected) | TBA |
| Broadcom Site ID and entitlements (VCF cores; vSAN capacity add-on if used) | TBA |

---

## 11. Firewall — Ports and URLs

**Authoritative reference:** the complete VCF 9.1 port-and-protocol list (with plain-language source/destination names and a network diagram) is on the VMware Ports & Protocols portal — **[ports.broadcom.com](https://ports.broadcom.com/)** (filter by **VCF 9.1**). The list of internet addresses to allow is Broadcom's **Public URLs Required for Online Functionalities for VCF and vSphere Foundation** (TechDocs; linked from [KB 327186](https://knowledge.broadcom.com/external/article/327186/), which itself covers up to 9.0.x).

**Outbound internet addresses to allow** (all **TCP 443 / HTTPS**):

| Address | Purpose |
|---|---|
| `dl.broadcom.com` | Main software depot — all VCF downloads |
| `vcf.broadcom.com` | Licensing and downloads |
| `vcf.packages.broadcom.com` | Software packages — required for VCF 9.1.1 and later (KB 443166) |
| `eapi.broadcom.com` | Depot sign-in (OAuth tokens), licensing and vSAN compatibility data |
| `vvs.broadcom.com` | Validated-solution compatibility data |
| `vsanhealth.vmware.com` | vSAN hardware compatibility |
| `vcsa.vmware.com` | Telemetry |
| `auth.esp.vmware.com` | Update Manager download service |
| `storage.googleapis.com` | Depot CDN backend — *observed, not on Broadcom's published list; allow only if downloads fail* |

Apply this allowlist to the **VCF Management Services / Fleet** egress as well as to SDDC Manager. Remove the retired legacy addresses if present: `depot.vmware.com`, `hostupdate.vmware.com`, `vapp-updates.vmware.com`.

---

## 12. Software and Depot

**Online (has internet):** download the **VCF Installer 9.1.2** appliance (typically ~2 GB) from the Broadcom Support Portal. Everything else is then pulled automatically from the online depot (`dl.broadcom.com`).

**Offline (air-gapped / no internet):** build an **offline depot** — a copy of the software repository on a local server. Use a dedicated VM with a separate data disk (Broadcom KB 312168 recommends at least 1 TB; a full release is typically ~150 GB). For VCF 9.1 the **VCF Download Tool is the only supported way** to populate it — do not use third-party tools. After deployment, the depot is managed by the Fleet Depot Service from *VCF Operations* (see the [Offline Depot How-To](vcf-9.1-offline-depot-howto.md)).

> **Validate first (9.1):** you can deploy just the **VCF Installer appliance**, connect it to your depot (online or offline) and run the **full pre-check / validation** set — DNS forward+reverse, NTP, NIC speed, disk eligibility, ports — **before** committing to a full build. It also exports the config to JSON for reuse at real deploy time.

**Reference —** Broadcom guide: [Binary Management & Offline Depot (VCF 9.1)](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/lifecycle-management/binary-management-for-vmware-cloud-foundation/download-bundles-to-an-offline-depot.html)

---

## 13. Certificates

VCF manages most service certificates itself, but a few things must be right up front:

- Every appliance FQDN given to the Installer must be **lowercase** and resolvable **forward + reverse** — certificates are issued against these names, and **capital letters in FQDNs are rejected**.
- If you use an **HTTPS offline depot**, its certificate **must include a Subject Alternative Name (SAN) for the depot FQDN and/or IP** (include both to be safe) — missing SANs cause repeated trust prompts and "software depot" sync failures.
- If a proxy inspects SSL, load its **root CA** into the VCF Installer trust store (see Section 2).
- **9.1.2 trust-store change:** the **eMudhra** and **Sectigo "AAA Certificate Services"** root CAs have been removed from the SDDC Manager trust stores. A depot, proxy or other endpoint whose certificate chains to one of them will fail. Broadcom says not to add those roots back. Re-issue the endpoint certificate. As a temporary measure you can add only its issuing CA, then replace the certificate.

---

## 14. Jump Host

A dedicated management workstation with access to the VLANs above:

- **4 vCPU, 6 GB RAM**
- SSH client (PuTTY / Terminal), **Google Chrome**, WinSCP
- Internet access recommended (makes the build easier)

> **Remote access (optional).** If your security policy permits, providing the deployment team with remote access to the jump host (RDP/VNC, or a VPN / bastion into the management network) can reduce scheduling overhead and speed up troubleshooting. Any such access should follow your organisation's security and approval processes.

---

## 15. Naming Standard

Agree a naming convention before you start, applied to the datacenter, clusters, port groups, datastores, switches, etc. Example pattern `org-sddc-m01-<object>`:

`org-sddc-m01-vds-01` · `org-sddc-m01-san01` · `org-sddc-m01-uplink-pg-1`

**All names must be lowercase — no capital letters anywhere** (hosts, vCenters, every endpoint), or bring-up validation fails.

---

## 16. Passwords

VCF 9.1 enforces strong passwords. Each must have:

- **15–20 characters** (some accounts, e.g. vCenter `administrator@vsphere.local`, allow at most 20)
- At least **1 uppercase**, **1 lowercase**, **1 number**, and **1 special character**
- For special characters, use only `!` `@` `#` `$` `^`; these are valid for every VCF component
- No username fragments or dictionary words

**Reference —** exact per-component policy: [Default Password Requirements for VCF Components](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/fleet-management/manage-passwords/default-password-requirements-for-vcf-components.html)

---

## Already on 9.1.0 or 9.1.1?

Patch to 9.1.2 before the PoC. Broadcom's 9.1.2 release notes say:

- **Do not use the "Upgrade All" button** in VCF Operations until its dependencies are met.
- Patch the **VCF Management Services fleet lifecycle component to 9.1.2 first**, before any other component.
- Do not patch VCF Operations in parallel with other components.
- From 9.1.0: also patch the Management Services runtime before the identity broker and Salt RaaS, and VCF Automation before the migration service engine.

---

*Checked against the VCF 9.1.2 and 9.1.1 release notes and Bills of Materials, plus Broadcom TechDocs (Deploy VCF Management Services; Default Password Requirements; MTU Guidance), KB 327186 and KB 443166 (public URLs) and field experience. Verify against your exact 9.1.x build before deployment.*

**Sources:** [VCF 9.1.2 Release Notes](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/release-notes/vmware-cloud-foundation-9-1-2-0-release-notes.html) · [9.1.2 BOM](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/release-notes/vmware-cloud-foundation-9-1-2-0-release-notes/vmware-cloud-foundation-9-1-2-0-bill-of-material.html) · [VCF Installer 9.1.2 Release Notes](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/release-notes/vmware-cloud-foundation-9-1-2-0-release-notes/sddc-manager-9-1-2-0-release-notes.html) · [VCF 9.1.1 Release Notes](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/release-notes/vmware-cloud-foundation-9-1-1-0-release-notes.html)
