# Duncan E. Murphy — Infrastructure & Operations Portfolio

**I design, provision, and operate a multi-node Linux compute cluster over a Tailscale mesh** —
self-hosted inference, shared storage, DNS failover, network monitoring, and hardened remote
access. The screenshots and system diagrams below are systems I built and run myself.

📧 demurphy242@gmail.com · [github.com/DMoneyManZ](https://github.com/DMoneyManZ) · source in private repos, live walkthrough on request

---

## The homelab I run

A four-node personal data center on a private [Tailscale](https://tailscale.com) mesh. Every service
below runs on hardware I provisioned, networked, and keep online.

```mermaid
flowchart TB
    subgraph net["Tailscale mesh (WireGuard, private overlay)"]
        mac["MacBook Pro<br/>control / dev node"]
        imac["iMac<br/>Ollama inference"]
        legion["Legion (NVIDIA GPU)<br/>LocalAI · NAS · services"]
        deck["Steam Deck<br/>key-only SSH node"]
    end
    mac --- imac
    mac --- legion
    mac --- deck
    imac --- legion

    legion --> cluster["LLM Cluster<br/>node-manager + agents"]
    legion --> nas["RayZen Data Station<br/>NAS · FTP · WebDAV · netboot"]
    mac --> dns["DNS Watchdog<br/>failover monitor"]
    mac --> netcics["NETCICS<br/>network visibility"]

    classDef node fill:#0d7a83,stroke:#083b40,color:#fff;
    classDef svc fill:#1f2b35,stroke:#0d7a83,color:#e6edf3;
    class mac,imac,legion,deck node;
    class cluster,nas,dns,netcics svc;
```

## Skills → evidence

Mapped to what a data-center / infrastructure technician role asks for:

| Skill | Where I demonstrate it |
|---|---|
| **Linux provisioning & bring-up** | `jarvis-legion-node` (one-click NVIDIA/CUDA node installer), `rayZen-llm-burrito-ai` (cross-platform node provisioner) |
| **Networking & monitoring** | **NETCICS** (live per-process + LAN device monitoring, nmap/arp-scan), **DNS Watchdog** (failover), Host-Buddy (nftables, port-allocation engine) |
| **Remote management** | **SSHServ** (key-only SSH hardening over Tailscale), whole cluster operated remotely across the mesh |
| **Clustering & self-hosting** | **Local LLM Cluster** (hub-and-spoke GPU pooling), **RayZen Data Station** (self-hosted NAS) |
| **Storage & recovery** | **RayZen Data Station** (quotas, FTP, WebDAV, iPXE netboot recovery drive) |
| **Security & hardening** | SSHServ, Argon2id + MFA + RBAC + audit logging in Host-Buddy, dual-agent host monitor |
| **Automation & CI** | GitHub Actions test pipelines, systemd/launchd service units, idempotent installers |

---

# Infrastructure & operations

## Local LLM Cluster
A hub-and-spoke inference cluster that pools GPU capacity across nodes behind one endpoint —
a FastAPI **node manager** (JWT auth, least-loaded router, VRAM-aware placement optimizer, log
aggregation) with a pure-Python **node agent** that heartbeats and proxies inference, plus a live
fleet dashboard. Validated by a 40-case test suite and an 18/18 integration smoke check against
mock nodes; live multi-node bring-up in progress.

```mermaid
flowchart LR
    client["OpenAI-compatible<br/>client"] --> mgr
    subgraph mgr["Node Manager (FastAPI :8090)"]
        auth["JWT auth"] --> router["least-loaded router"] --> opt["VRAM-aware<br/>optimizer"]
    end
    router -->|route| a1["Agent · node A<br/>Ollama"]
    router -->|route| a2["Agent · node B<br/>Ollama"]
    a1 -.heartbeat + models.-> mgr
    a2 -.heartbeat + models.-> mgr
```

*Live fleet-dashboard capture coming from the running cluster.*

## RayZen Data Station — self-hosted NAS
`RayZens-stor-et` — a self-hosted LAN network-attached storage service: token auth, per-user
storage quotas, an FTP server, WebDAV mounts, an **iPXE netboot recovery drive**, live node-status
telemetry, and an admin control center. FastAPI backend (~2,760 LOC, 170+ backend tests) with a
React/Vite front end.

```mermaid
flowchart TB
    subgraph station["RayZen Data Station (:8770)"]
        api["FastAPI API<br/>auth · quotas · admin"]
        ftp["FTP :2121"]
        dav["WebDAV /dav"]
        boot["iPXE netboot menu"]
    end
    users["LAN / tailnet clients"] --> api
    users --> ftp
    users --> dav
    pxe["diskless machine"] -->|PXE boot| boot
```

*Dashboard and live FTP/WebDAV/netboot demo capture in progress.*

## DNS Watchdog
A cross-platform DNS failover monitor for a Pi-hole setup: heartbeat checks, automatic failover to
`1.1.1.1` when the primary resolver drops, structured logging, and systemd / launchd service units.
Backed by a focused test suite — classic infrastructure reliability tooling.

```mermaid
flowchart LR
    w["DNS Watchdog<br/>(systemd service)"] -->|probe every N s| pi["Pi-hole (primary)"]
    w -.on failure.-> cf["1.1.1.1 (failover)"]
    w --> log["structured uptime log"]
```

## NETCICS — network visibility console
A FastAPI network-visibility and defense console: live per-process connection monitoring, LAN
device discovery via `nmap`/`arp-scan`, per-device traffic analytics, background sentinel agents,
and an auto-refreshing network catalog.

![NETCICS console](shots/netcics-console.png)

## Host-Buddy ServerZ
A cPanel-style hosting-control platform: 32-product catalog (game servers, web, FTP, VPN, Windows
services, VMs), a **port-allocation engine**, watchdogs, a staged WAN go-live pipeline, an
**nftables DDoS shield**, and Argon2id + MFA admin auth with RBAC and audit logging. 26/26 hosting
test suite passing.

![Catalog](shots/hostbuddy-catalog.png)
*AI-assisted deploy concierge and the product catalog.*

![Network go-live pipeline](shots/hostbuddy-network.png)
*Staged WAN exposure: six methods, each gated — nothing goes live without explicit confirmation.*

## SSHServ
A one-shot installer for key-only SSH to a node over Tailscale: an `sshd` hardening drop-in, a
static `tailscaled` service unit, and connect-info diagnostics. Password auth off, keys only,
firewall scoped to the tailnet.

---

# Applications

## CareerOps
Career operations center: a multi-résumé dashboard with criteria scoring, PDF/DOCX rendering, live
job search over Greenhouse / Lever / USAJOBS APIs with per-position cover-letter generation, a
credential-gated encrypted vault, and an AI outreach agent.

![CareerOps dashboard](shots/careerops-dashboard.png)
![CareerOps job search](shots/careerops-jobs.png)

## IPResolveID
A Next.js device-ID / credential-registration app: WAN / ISP / geo / VPN detection, a device
fingerprint hash, and a reusable PBKDF2 role-tiered auth framework.

![IPResolveID](shots/ipresolveid.png)

## PYScriptApp
A Python script launcher that turns any script's functions into interactive run forms — a Gradio
web UI plus a PySide6 native app, with an Ollama-backed "Scan & Repair" that fixes broken scripts
without ever auto-overwriting.

![PYScriptApp](shots/pyscriptapp.png)

## Deck Command Project Manager
A native PySide6 project-management app + supervisor daemon: 16 docks and an agent orchestra that
coordinates this whole portfolio from one console.

![Project Manager](shots/projectmanager.png)
*Projects, Alerts, Console, and Output docks managing the full portfolio in one native app.*

---

# Other work

Data-science and research projects — included to show range, not central to the infrastructure focus above.

- **Capital Desk** — a multi-agent trading-research desk with hard risk caps and go-gated execution (paper / validated with a single hard-capped test trade).
- **MLB Predictive Analysis** — a baseball win-probability + live moneyline toolkit (numpy models, dashboard, reports).
- **SportsDashBets** — a sports-analytics dashboard with encrypted routing.

![Capital Desk](shots/capital-desk.png)
*Agent roster (Approver, Deepdive, Filing, Ledger, Oracle, Pulse, Relay). Balances redacted.*

![SportsDashBets](shots/sportsdashbets-demo.png)

---

<sub>Diagrams and figures reflect real systems I built and operate. Application source lives in private
repositories; I'm happy to give a live walkthrough or a read-only tour on request.</sub>
