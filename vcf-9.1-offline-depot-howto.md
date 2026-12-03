# VCF 9.1 Offline Depot — How‑To

> **About this guide:** PoC guidance for **VCF 9.1.2** · Last verified: **4 December 2026**
>
> "We" means the PoC team. For production designs, Broadcom TechDocs is the authoritative reference. Anything marked **Field tip** comes from field experience or community posts rather than the official documentation.

How to build a **local offline software depot** for VMware Cloud Foundation 9.1 using the
**VCF Download Tool (VCFDT)**, host it on a web server, and point VCF at it.

Written for **VCF 9.1.2**. Use the **VCF Download Tool build that matches your target release** (9.1.2 = build 25936684; 9.1.1 = 25713929).

This guide includes the commands for each step. Replace the `<PLACEHOLDERS>` and `example.com` names
with values from your environment. The depot server is called `vcf-depot.example.com` throughout,
matching the [PoC Prerequisites](vcf-9.1-poc-prerequisites.md).

---

## 1. What is an offline depot, and why?

VCF normally reaches Broadcom over the internet (`dl.broadcom.com`) to download the software bundles
it needs to **install, upgrade, and patch** itself. In an **air‑gapped or restricted** environment
that path isn't available to the VCF appliances.

An **offline depot** solves this: you download all the bundles **once** (on a machine that *does*
have internet), copy them to a local web server, and tell VCF to fetch from that local server.

```
                    ┌─────────────────────┐         ┌──────────────────────────┐
  Internet  ───────▶│  VCF Download Tool  │ ──────▶ │  depot/  (local folder)  │
 (Broadcom)         │  (download host)    │ download│  bundles + metadata      │
                    └─────────────────────┘         └────────────┬─────────────┘
                                                                 │ served over HTTP/HTTPS
                                                                 ▼
                                              ┌───────────────────────────────────┐
                                              │  VCF Installer / Fleet / SDDC Mgr  │
                                              │  configured to use the offline URL │
                                              └───────────────────────────────────┘
```

**Documented procedure vs field tips:**

| Method | Status |
|---|---|
| Download with VCFDT, serve over **HTTPS with basic auth**, connect in the **VCF Installer UI** | **Documented procedure** — use this by default |
| Plain HTTP depot, configured through the Installer API | Field tip (new 9.1 capability) |
| Python `http.server` or helper script as the web server | Field tip — fine for a PoC; use your organisation's standard web server beyond that |
| Fleet Depot API call; 9.0 LCM property workaround | Field tip — rarely needed |
| Side-loading binaries instead of a web server | Field tip |

**Five steps:**

| Section | What you do | Tool |
|------:|-------------|------|
| 3 | **Install** the download tool | Download host |
| 4 | **Get the activation code** for this depot | VCFDT + VCF Business Services console |
| 5 | **Download** bundles, ESX and Supervisor/VKS artifacts | `vcf-download-tool` |
| 6 | **Serve** the download folder over HTTP/HTTPS | Web server / Python |
| 7 | **Point VCF** at the depot URL (or side-load instead) | VCF Installer API / UI |

---

## 2. Prerequisites

- A Linux host **with internet access** to run the downloads (the "download host").
- Accounts:
  - A **Broadcom Support Portal** account, to download the tool.
  - A role on the **VCF Business Services console** (`vcf.broadcom.com`) for the site that holds your VCF entitlement: Tenant Administrator, Site Access or Product Administrator. This is needed to register the depot and get the activation code.
- **Disk space:** Broadcom's offline-depot KB 312168 recommends a dedicated disk of **at least 1 TB**. In the field, the Installer-only binaries are about 65 GB, and a full release including ESX is about 150 GB. Check the size `binaries list` reports before downloading.
- **Network:** the **VCF Installer / SDDC Manager** and the **VCF Management Services (Fleet)** nodes must be able to reach the depot **host:port**.

---

## 3. Install the VCF Download Tool

1. Broadcom Support Portal: **My Downloads → VMware Cloud Foundation → (your version) →
   Drivers & Tools**, download `vcf-download-tool-<version.build>.tar.gz`.
   Broadcom's 9.1 procedure says to use **VCFDT 9.1.1 or later**; use the build matching your target release.
2. Copy it to the download host and extract. It unpacks to `vcf-download-tool-<version.build>/`, whose `bin/`
   folder holds `vcf-download-tool` and `lcm-bundle-transfer-util`:
   ```bash
   tar -xzf vcf-download-tool-*.tar.gz -C /opt/
   cd /opt/vcf-download-tool-*/bin
   chmod +x vcf-download-tool lcm-bundle-transfer-util
   ```
3. Confirm it runs:
   ```bash
   ./vcf-download-tool --version
   ```

Commands available: `binaries`, `metadata`, `releases`, `esx`, `depot`, `configuration`, and `artifacts`
(9.1.1 and later). During ESX downloads, progress is logged to `./logs/esximage.log`.

---

## 4. Get the activation code

From 9.1, **the activation code is Broadcom's documented credential**. It is the only one that
`esx download` and `artifacts` accept. KB 443647 says download tokens are no longer used for depot
authentication. Some builds still accept a legacy token for `binaries`, `metadata` and `releases`
(`--depot-download-token-file`). Never pass an activation code to the token flag: that returns
HTTP 403 (KB 442857).

1. Generate this depot's unique ID:
   ```bash
   ./vcf-download-tool configuration generate --software-depot-id
   ```
2. At **https://vcf.broadcom.com** (VCF Business Services console):
   - Select the tenant and the Site ID that hold your VCF entitlement.
   - Go to **Software Depot Registrations → New Registration** and paste the ID.
   - Copy the `depotDownloadActivationCode`.

   The tool may print a `vcf.broadcom.net` link; use **vcf.broadcom.com** (KB 441033).
3. Save it as a one-line file:
   ```bash
   echo '<YOUR_ACTIVATION_CODE>' > /path/to/activation-code.txt
   ```

> **Note:** Treat the activation‑code file as a secret — never commit it to source control.

---

## 5. Download the bundles

`--sku` is `VCF` (or `VVF` for vSphere Foundation). `--depot-store` chooses where everything lands.
Re‑running into the same store is **cumulative** (it adds and never overwrites), and multiple
releases and patches can share one store.

**Which version to pass:** every published example uses `--vcf-version=9.1.0`, which selects the
**9.1 release family**. In VCFDT 9.1.1 and later, **`--latest` defaults to true**, so you get the newest
version of each component. Pass `--latest false` to get every patch. To pull one specific patch, use
`--patches-only --component <NAME> --component-version <x.y.z.n>`.

**Before downloading, confirm what you will get:**
- Run `releases list` to see valid version strings.
- Run `binaries list` and check the component versions match the **9.1.2 Bill of Materials**, e.g. SDDC Manager / Installer 9.1.2.0 build 25936686.

A manifest that doesn't match your Installer version leaves it stuck at "Initializing binary database"
(KB 447589).

List what's available:
```bash
./vcf-download-tool releases list --depot-download-activation-code-file=/path/to/activation-code.txt
./vcf-download-tool binaries list --depot-download-activation-code-file=/path/to/activation-code.txt \
  --vcf-version=9.1.0 --sku=VCF --type=INSTALL --automated-install
```

Download the **install** bundles (what the VCF Installer needs for a fresh deploy):
```bash
./vcf-download-tool binaries download --depot-download-activation-code-file=/path/to/activation-code.txt \
  --depot-store=/path/to/depot --vcf-version=9.1.0 --sku=VCF --type=INSTALL --automated-install
```
`--type INSTALL` returns only Day-0 components. Day-N components (e.g. Operations for Logs or
Networks) need `--component <ID>` (KB 442857).

Download the **upgrade** bundles (add `--patches-only` for patch versions only, or `--upgrades-only`
for upgrade versions only):
```bash
./vcf-download-tool binaries download --depot-download-activation-code-file=/path/to/activation-code.txt \
  --depot-store=/path/to/depot --vcf-version=9.1.0 --sku=VCF --type=UPGRADE
```
ESX upgrade bundles need `--component ESX_HOST --type UPGRADE` (KB 442857).

Download the **ESX** images (activation code only):
```bash
./vcf-download-tool esx download --depot-download-activation-code-file=/path/to/activation-code.txt \
  --depot-store=/path/to/depot
```
By default every ESX platform and version is fetched.
- To see the current selection: `./vcf-download-tool esx configuration -G`.
- To trim it, disable platforms with `-D <platform>`, e.g. `-D embeddedEsx-7.0-INTL`.
- Do **not** use `esx download -f/--force`: it wipes the depot store.

Download the **Supervisor / VKS artifacts** (activation code only; VCFDT 9.1.1+). Needed for
Supervisor, VKS, Kubernetes releases and VKS standard packages in an air-gapped site:
```bash
./vcf-download-tool artifacts list --sku=VCF --vcf-version=9.1.0 \
  --depot-download-activation-code-file=/path/to/activation-code.txt
./vcf-download-tool artifacts download --sku=VCF --vcf-version=9.1.0 \
  --depot-download-activation-code-file=/path/to/activation-code.txt --depot-store=/path/to/depot
```
Artifacts that are OCI images download as TAR files. Upload them with the tool, following Broadcom's
offline-mode OCI procedure.

**Behind a proxy?**
- Add `--proxy-server=<FQDN:Port>`, plus `--proxy-user` and `--proxy-user-password-file` if it needs auth.
- `--proxy-https` requires the proxy certificate imported with `keytool` into the tool's JRE trust store, `<tool root>/jre/lin64/lib/security/cacerts`.
- Kerberos and NTLMv2 proxy authentication are not supported.
- The proxy options apply to `binaries`, `metadata`, `releases`, `esx` and (9.1.1+) `artifacts`, but not to `depot`.

> **Important — use the tool's folder as-is.** `/path/to/depot` holds the full Broadcom depot layout:
> - Bundles and metadata under `PROD/`: `vcfManifest.json`, `productVersionCatalog.json`, compatibility data and the vSAN HCL.
> - ESX content under `umds-patch-store/`.
>
> VCF reads that metadata; copying individual bundle files into a folder **will not work**. When moving
> to a newer release, re-run the download (or `metadata download`) so `vcfManifest.json` is current.

---

## 6. Serve the depot over HTTP/HTTPS

Publish the **`--depot-store` folder itself as the web root** (not `PROD/`). Rules for any web server:
- Turn off web and proxy caching (KB 447589).
- Files must be readable: directories 755, files 644 (KB 452800).

> **Default:** an offline depot uses **HTTPS with basic authentication**, which the Installer UI supports.
>
> **New in VCF 9.1:** the VCF Installer and Fleet Depot Service can also use a **plain HTTP** offline
> depot **with no basic auth** — but **only when configured via the API** (the 9.1 Installer **UI**
> does *not* support an HTTP offline depot). See section 7. *(Field tip.)*

**HTTPS requirements:**
- The certificate must carry a SAN for the depot FQDN, and for the IP if you connect by IP.
- For a self-signed or private CA, supply the chain (`trustedCertificates` in the API) or accept it in the UI.
- TLS 1.2 or 1.3.
- 9.1.1 rejects depot FQDNs with non-IANA top-level domains such as `.lab`, `.local` or `.internal`. Use the IP or a real domain (KB 460604).

### Option A — Simplest (HTTP, no auth) — field tip
```bash
cd /path/to/depot
python3 -m http.server 8888 --bind 0.0.0.0
# depot URL becomes:  http://vcf-depot.example.com:8888
```

### Option B — HTTP/HTTPS **with** auth — field tip (community helper script)
For a PoC, the community `http_server_auth.py` helper works; download it from the post linked below, then:
```bash
# HTTP + basic auth:
python3 http_server_auth.py --bind 0.0.0.0 --user <USER> --password '<PASSWORD>' \
  --port 8888 --directory /path/to/depot

# HTTPS + basic auth (generate the certificate and key first, per his post):
python3 http_server_auth.py --bind 0.0.0.0 --user <USER> --password '<PASSWORD>' \
  --port 443 --directory /path/to/depot --certfile <your.crt> --keyfile <your.key>
```
Points to watch:
- Use **Python 3.12 or earlier** for the HTTPS variant; readers report failures on 3.13.
- Point `--certfile` and `--keyfile` at the files you generated.
- If ESX sync fails with auth on, serve `umds-patch-store/` without auth and keep auth on `PROD/`. On 9.0, ESX sync failed when basic auth covered that path.

**Reference (community blog) —** Script + cert‑generation snippet: [Quick Tip — Host VCF Offline Depot with Python SimpleHTTPServer + Auth](https://williamlam.com/2025/01/quick-tip-easily-host-vmware-cloud-foundation-vcf-offline-depot-using-python-simplehttpserver-with-authentication.html)

### Keep it running with systemd
Create `/etc/systemd/system/depot-server.service` (runs as an unprivileged user; port 8888 needs no root):
```ini
[Unit]
Description=VCF 9.1 offline depot
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=<DEPOT_USER>
WorkingDirectory=/path/to/depot
ExecStart=/usr/bin/python3 -m http.server 8888 --bind 0.0.0.0 --directory /path/to/depot
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```
Enable and start:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now depot-server.service
```

---

## 7. Point VCF at the depot

**HTTPS + basic auth:** enter the depot URL, username and password in the **VCF Installer UI**
(depot settings, offline depot). No API is needed.

**HTTP (no auth) — field tip:** must be set **via the API**, because the Installer UI rejects HTTP.
The calls below follow community walkthroughs (linked under Sources); check them against your build's
API reference.

### VCF Installer — before the fleet is deployed  (token: `/v1/tokens` → `accessToken`)
```bash
SM=https://vcf-installer.example.com
TOKEN=$(curl -sk -X POST $SM/v1/tokens -H 'Content-Type: application/json' \
  -d '{"username":"admin@local","password":"<INSTALLER_ADMIN_PASSWORD>"}' \
  | python3 -c 'import sys,json;print(json.load(sys.stdin)["accessToken"])')

curl -sk -X PUT $SM/v1/system/settings/depot \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"depotConfiguration":{"isOfflineDepot":true,"url":"http://vcf-depot.example.com:8888"}}'
```

> **API schema notes (9.1.1):**
> - Use `depotConfiguration.url`, not the older `hostname` + `port` fields.
> - The same schema has `offlineAccount: {username, password}` for authenticated depots, and `depotConfiguration.trustedCertificates` for a self-signed HTTPS chain ([DepotSettings](https://developer.broadcom.com/xapis/sddc-manager-api/9.1.1/data-structures/DepotSettings/), [DepotConfiguration](https://developer.broadcom.com/xapis/sddc-manager-api/9.1.1/data-structures/DepotConfiguration/)).
> - No 9.1 blog example of HTTPS + auth through the API is published, so test it on your build, or use the UI.

### VCF Fleet Depot Service — usually not needed (field tip)

Depot configuration set through the Installer **carries over to the deployed Fleet automatically**. Use the call below only to change the depot after deployment, or if you used the
9.0 workaround described at the end of this section.

The Fleet uses a **different token endpoint** from the Installer, so mint a fresh token; do not reuse
the Installer's `$TOKEN`.
- The token comes from the **VCF Management Services runtime** FQDN.
- The request is form-encoded, and the response field is `access_token` (snake_case).
- Use the user and password for your build.
```bash
MS=https://vcf-runtime.example.com   # VCF Management Services runtime FQDN (token host)
FLEET=https://vcf-fleet.example.com  # VCF Fleet component FQDN

FTOKEN=$(curl -sk -X POST $MS/api/v1/identity/token \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=password' \
  --data-urlencode 'username=<USER>' \
  --data-urlencode 'password=<PASSWORD>' \
  | python3 -c 'import sys,json;print(json.load(sys.stdin)["access_token"])')

curl -sk -X PUT $FLEET/depot-service/api/depot/v1/connectivity \
  -H "Authorization: Bearer $FTOKEN" -H 'Content-Type: application/json' \
  -d '{"depotConfiguration":{"depotType":"OFFLINE","url":"http://vcf-depot.example.com:8888"}}'
```

After deployment the depot is managed by the **Fleet Depot Service** from **VCF Operations**
(**Build → Software Depot**; menu names can differ by build). Your
downloaded bundles appear there for install, upgrade and patch.

> **9.1.1 display issue:** after an SDDC Manager upgrade, the depot settings may show *Hostname, Port and Username* instead of the depot URL. Broadcom's workaround: disconnect and reconnect using the URL format, or Edit and Save.

> **9.1.2 HTTPS depots:** the eMudhra and Sectigo "AAA Certificate Services" roots were removed from the SDDC Manager trust stores.
> - If your HTTPS depot certificate chains to either, re-issue it before patching to 9.1.2.
> - Broadcom allows adding only the specific issuing CA as a **temporary** measure; plan to replace the certificate.

> **VCF 9.0 workaround (field tip, for reference only):** 9.0 had no native HTTP support.
> - **The workaround:** set the LCM property `lcm.depot.adapter.httpsEnabled=false` in `/opt/vmware/vcf/lcm/lcm-app/conf/application-prod.properties`, then run `systemctl restart lcm`.
> - **9.1:** it still applies, but basic authentication is still required. Prefer the 9.1 API method.
> - **Side effects:** the property is overwritten on upgrade and disables HTTPS globally while set (KB 415485).

### Alternative — side-load binaries (no depot web server) — field tip

In 9.1 you can skip the web server and **upload** binaries directly with VCFDT.

**To the VCF Installer, before deployment.** First copy the depot to the Installer's NFS mount and set
ownership (`chown -R vcf_lcm:vcf`, `chmod -R 750`). Then run:
```bash
vcf-download-tool binaries upload -d /nfs/vmware/vcf/nfs-mount/<DEPOT>/ -f <installer-fqdn> \
  -u admin@local --sddc-manager-user-password-file /path/to/pass.txt
```

**To the Fleet Depot Service, after deployment.** `depot` commands have no proxy support.
```bash
vcf-download-tool depot binaries upload --ops-fqdn=<ops-fqdn> --ops-auth-source=LOCAL --ops-user=admin \
  --ops-user-password-file=/path/to/ops-pass.txt --depot-fqdn=<fleet-fqdn> --vcf-version=9.1.0.0 \
  --depot-store=/path/to/depot --sku=VCF --type=INSTALL
```

Notes:
- Uploading a whole directory can need up to **2× the space** on the machine running the upload, because it is packaged first.
- The Fleet Depot has no UI for side-loaded binaries.
- vCenter, ESX and NSX bundles stay in SDDC Manager.
- Known issue: the Avi (`NSX_ALB`) binary is missing from the Fleet upload list; upload it to SDDC Manager instead.

See the side-loading walkthrough under Sources.

---

## 8. Quick reference — the whole flow

```bash
# 1. ID + activation code (section 4)
./vcf-download-tool configuration generate --software-depot-id
#    register ID at vcf.broadcom.com → save code to /path/to/activation-code.txt

# 2. Download (section 5): install + upgrade + ESX + Supervisor/VKS artifacts
C=--depot-download-activation-code-file=/path/to/activation-code.txt
D=--depot-store=/path/to/depot
./vcf-download-tool binaries download $C $D --vcf-version=9.1.0 --sku=VCF --type=INSTALL --automated-install
./vcf-download-tool binaries download $C $D --vcf-version=9.1.0 --sku=VCF --type=UPGRADE
./vcf-download-tool esx download $C $D
./vcf-download-tool artifacts download $C $D --vcf-version=9.1.0 --sku=VCF

# 3. Serve /path/to/depot (section 6)
sudo systemctl enable --now depot-server.service     # http://vcf-depot.example.com:8888

# 4. Point VCF at it (section 7): Installer UI for HTTPS + auth, Installer API for HTTP
```

---

## 9. Sources

- **Broadcom** — [VCF 9.1.2 Release Notes](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/release-notes/vmware-cloud-foundation-9-1-2-0-release-notes.html)
- **Broadcom** — [Download bundles to an offline depot (VCF 9.1)](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/lifecycle-management/binary-management-for-vmware-cloud-foundation/download-bundles-to-an-offline-depot.html)
- **Broadcom** — [VCF Download Tool command reference (9.1)](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/lifecycle-management/binary-management-for-vmware-cloud-foundation/what-is-the-vcf-download-tool-.html) · [General options](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/lifecycle-management/binary-management-for-vmware-cloud-foundation/what-is-the-vcf-download-tool-/vcf-download-tool-general-options.html) · [Artifacts commands](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/lifecycle-management/binary-management-for-vmware-cloud-foundation/what-is-the-vcf-download-tool-/vcf-download-tool-artifacts-commands.html)
- **Broadcom KBs** — [312168](https://knowledge.broadcom.com/external/article/312168/vcf-offline-depot-deployment.html) (offline depot) · [443647](https://knowledge.broadcom.com/external/article/443647) (activation code) · [442857](https://knowledge.broadcom.com/external/article/442857) (missing ESX / Day-N) · [447589](https://knowledge.broadcom.com/external/article/447589) · [452800](https://knowledge.broadcom.com/external/article/452800) · [460604](https://knowledge.broadcom.com/external/article/460604) · [441033](https://knowledge.broadcom.com/external/article/441033) · [460162](https://knowledge.broadcom.com/external/article/460162)

**Community (field tips — not official documentation):**

- **William Lam** — [VCF 9.1: New HTTP Offline Depot Support](https://williamlam.com/2026/05/vcf-9-1-new-http-offline-depot-support-for-vcf-installer-fleet-depot-service.html)
- **William Lam** — [VCF 9.1: VCF Download Tool (VCFDT) Cheatsheet](https://williamlam.com/2026/05/vcf-9-1-vcf-download-tool-vcfdt-cheatsheet.html)
- **William Lam** — [Side-loading VCF 9.1 binaries for air-gapped environments](https://williamlam.com/2026/06/vcf-9-1-side-loading-vcf-binaries-into-vcf-installer-fleet-depot-service-for-air-gapped-environments.html)
- **William Lam** — [Host VCF Offline Depot with Python SimpleHTTPServer + Auth](https://williamlam.com/2025/01/quick-tip-easily-host-vmware-cloud-foundation-vcf-offline-depot-using-python-simplehttpserver-with-authentication.html)
- **William Lam** — [VCF Software Depot Structure Deep Dive](https://williamlam.com/2025/10/vcf-software-depot-structure-deep-dive-for-install-upgrade.html)
