# Duncan E. Murphy — Portfolio Demos

Screenshots and demonstrations of applications I designed, built, and operate.
Full source in private repositories — walkthrough available on request.
📧 demurphy242@gmail.com · [github.com/DMoneyManZ](https://github.com/DMoneyManZ)

---

## Host-Buddy ServerZ
cPanel-style hosting-control platform: 32-product catalog (game servers, web,
FTP, VPN, Windows services, VMs), port-allocation engine, watchdogs, staged
WAN go-live pipeline, nftables DDoS shield, Argon2id+MFA admin auth with RBAC
and audit logging. 26/26 hosting test suite passing.

![Catalog](shots/hostbuddy-catalog.png)
*AI-assisted deploy concierge and the product catalog.*

![Network go-live pipeline](shots/hostbuddy-network.png)
*Staged WAN exposure: six methods, each gated — nothing goes live without explicit confirmation.*

## NETCICS
Network-visibility and defense console (FastAPI): live per-process connection
monitoring, LAN device discovery (nmap/arp-scan), per-device traffic
analytics, background sentinel agents, auto-refreshing network catalog.

![NETCICS console](shots/netcics-console.png)

## CareerOps
Career operations center: multi-resume dashboard with criteria scoring,
PDF/DOCX rendering, live job search over Greenhouse/Lever/USAJOBS APIs with
per-position cover-letter generation, credential-gated encrypted vault, and an
AI outreach agent.

![CareerOps dashboard](shots/careerops-dashboard.png)
![CareerOps job search](shots/careerops-jobs.png)

## Capital Desk
Multi-agent trading research desk with hard risk caps and go-gated autonomous
execution; validated end to end with a live hard-capped test trade.

![Capital Desk](shots/capital-desk.png)
*Overview with the agent roster (Approver, Deepdive, Filing, Ledger, Oracle, Pulse, Relay). Balances redacted.*

## Deck Command Project Manager
Native PySide6 project-management app + daemon: 16 docks and an agent
orchestra coordinating this whole portfolio.

![Project Manager](shots/projectmanager.png)
*Projects, Alerts, Console, and Output docks managing the full portfolio in one native app.*

## Security Tooling Suite
- **ProtectionAgent** — dual-agent host malware/behavioral monitor with watchdog dashboard.
- **SSHServ** — key-only SSH over a Tailscale mesh for hardened remote administration.
- **IPResolveID** — Next.js device-ID/credential registration app with a reusable PBKDF2 auth framework.

![IPResolveID](shots/ipresolveid.png)

## Analytics
- **MLB Predictive Analysis** — baseball prediction + live moneyline toolkit.
- **SportsDashBets** — sports analytics dashboard with encrypted routing.

![SportsDashBets](shots/sportsdashbets-demo.png)

## PYScriptApp
Python script launcher (Gradio web + PySide6 native) with a Scan & Repair
engine that detects and explains errors in loaded scripts.

![PYScriptApp](shots/pyscriptapp.png)

## agent-workspace
Multi-agent AI development workspace: defined team roles and a repeatable
run-plan loop coordinating 5-6 build agents plus a reviewer.
