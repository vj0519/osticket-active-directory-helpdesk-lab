# Enterprise IT Helpdesk & Active Directory Homelab Simulation

A hands-on, end-to-end IT Support and Systems Administration lab simulating realistic Tier 1 troubleshooting, Tier 1 → Tier 2 incident escalation, SLA tracking, and Knowledge Base authoring using **osTicket** and **Windows Server 2022 Active Directory**.

Rather than relying on synthetic textbook scenarios, every incident in this repository was **intentionally injected at the OS, service, DNS/DHCP, or Group Policy layer**, diagnosed using standard Windows administrative tools, documented with structured root-cause notes, and resolved with clear end-user communication.

## Table of Contents

- [Lab Architecture & Topology](#lab-architecture-topology)
- [Tech Stack & Tools Used](#tech-stack-tools-used)
- [Support & Documentation Workflow](#support-documentation-workflow)
- [Helpdesk Dashboard & SLA Report](#helpdesk-dashboard-sla-report)
- [Resolved Ticket Gallery](#resolved-ticket-gallery)
  - [Tier 1 Support Tickets (IT Support)](#tier-1-support-tickets-it-support)
  - [Tier 1 → Tier 2 Escalated Incident (IT Support → Network Team)](#tier-1-tier-2-escalated-incident-it-support-network-team)
- [Knowledge Base (KB) Documentation](#knowledge-base-kb-documentation)
  - [Public: Account & Access](#public-account-access)
  - [Public: Printing & Network](#public-printing--network)
  - [Internal: Agent SOP Runbook](#internal-agent-sop-runbook)
  - [Screenshots](#screenshots)

---
<a id="lab-architecture-topology"></a>
## Lab Architecture & Topology

All virtual machines run on an isolated host-only VirtualBox network (`LabNet — 192.168.100.0/24`) alongside a local XAMPP stack hosting the osTicket portal and MySQL database.

```text
+-------------------------------------------------------------------------+
|                    Host Workstation (VirtualBox + XAMPP)                |
|                                                                         |
|   +-----------------------------------------------------------------+   |
|   |  osTicket v1.17.8 Helpdesk Portal (Apache / PHP / MySQL)        |   |
|   |  • End-User Portal (/osticket) & Agent Panel (/osticket/scp)    |   |
|   |  • Departments: IT Support (Tier 1) | Network Team (Tier 2)     |   |
|   |  • SLA Plans, Help Topics, Public & Internal Knowledge Base     |   |
|   +-----------------------------------------------------------------+   |
+------------------------------------+------------------------------------+
                                     |
                         LabNet (192.168.100.0/24)
                                     |
          +--------------------------+--------------------------+
          |                                                     |
          v                                                     v
+-----------------------------------+   +-----------------------------------+
|  DC01 (Windows Server 2022)       |   |  DESKTOP-1KNRB3J (Windows 11)     |
|  IP: 192.168.100.10               |   |  IP: DHCP (192.168.100.x)         |
|                                   |   |                                   |
|  • Active Directory (lab.local)   |   |  • Domain-joined client           |
|  • DNS & DHCP Server              |   |  • RSAT Management Tools          |
|  • File & Print Services          |   |  • Simulated end-user workstation |
|  • Group Policy (GPMC)            |   |    (Maria Santos, John Cruz,      |
|                                   |   |     Elena Reyes)                  |
+-----------------------------------+   +-----------------------------------+
```

---
<a id="tech-stack-tools-used"></a>
## Tech Stack & Tools Used

| Category | Technologies |
|---|---|
| **Ticketing & ITSM** | osTicket v1.17.8 (Custom Help Topics, SLA Plans, Department Routing, Escalation Transfers, Public & Internal KB) |
| **Directory & Identity** | Windows Server 2022, Active Directory Domain Services (AD DS), Organizational Units (OUs), Security Groups, Group Policy Management (GPMC) |
| **Core Network Services** | Windows DNS Server, Windows DHCP Server, SMB File Shares, Windows Print Management |
| **Diagnostics & CLI** | PowerShell, `ipconfig`, `nslookup`, `nltest`, `gpresult`, `gpupdate`, `ping`, `services.msc`, Event Viewer |
| **Virtualization & Web Stack** | Oracle VM VirtualBox (`192.168.100.0/24`), XAMPP (Apache, PHP 8.x, MySQL/MariaDB) |

---
<a id="support-documentation-workflow"></a>
## Support & Documentation Workflow

Every ticket followed a standardized, real-world helpdesk lifecycle:

1. **Incident Reproduction**
   Faults were injected on `DC01` or `DESKTOP-1KNRB3J` (e.g., stopped services, DNS/DHCP misconfigurations, OU mismatches, locked accounts).

2. **Ticket Intake & Triage**
   Tickets were submitted via the osTicket User Portal (or logged on behalf of offline users), claimed by Tier 1 (`Vj Dumagat — IT Support`), and assigned the appropriate Help Topic, Priority, and SLA Plan.

3. **Structured Technical Documentation**
   Internal notes followed a strict past-tense, factual audit format without exposing sensitive credentials:
   `Issue → Troubleshooting → Cause → Resolution → Verification → Follow-up`

4. **Tier 1 → Tier 2 Escalation**
   Multi-user infrastructure outages were isolated at the workstation layer before being transferred to the Network Team (Tier 2) with a complete diagnostic handoff.

5. **Plain-Language User Communication & Closure**
   Users received jargon-free updates with self-service Knowledge Base links, followed by verification and formal ticket closure.

---
<a id="helpdesk-dashboard-sla-report"></a>
## Helpdesk Dashboard & SLA Report

Overview of ticket volume, response/service times, and department resolution metrics captured from the osTicket Agent Dashboard:

![osTicket Agent Dashboard](screenshots/03-Dashboard/dashboard-preview.png)

---
<a id="resolved-ticket-gallery"></a>
## Resolved Ticket Gallery
<a id="tier-1-support-tickets-it-support"></a>
### Tier 1 Support Tickets (IT Support)

| Ticket | Scenario | Priority | Root Cause & Resolution Summary | Images |
|---|---|---|---|---|
| **#01** | Forgotten Domain Password (`john.cruz` — HR) | Normal | Verified user identity and confirmed active/unlocked account in ADUC on `DC01`; reset password with "User must change password at next logon" enabled and delivered temporary credentials out-of-band. | [Header](screenshots/01-Tickets/t1-header-01.png) · [Thread](screenshots/01-Tickets/t1-thread-02.png) · [Closed](screenshots/01-Tickets/t1-resolved-03.png) |
| **#02** | Shared Folder Access Denied (`\\DC01\Sales` — `elena.reyes`) | High | Verified SMB share visibility (`net view \\DC01`) and NTFS permissions (`C:\Shares\Sales`); added `elena.reyes` to `Sales_Group` in ADUC on `DC01` to grant Modify access. | [Header](screenshots/01-Tickets/t2-header-01.png) · [Thread](screenshots/01-Tickets/t2-thread-02.png) · [Closed](screenshots/01-Tickets/t2-resolved-03.png) |
| **#03** | Stuck Print Queue & Paused Printer (`maria.santos`) | Normal | Stopped Spooler via PowerShell (`Stop-Service Spooler -Force`), cleared locked `.SPL`/`.SHD` files in `C:\Windows\System32\spool\PRINTERS`, restarted Spooler, and unchecked Pause Printing. | [Header](screenshots/01-Tickets/t3-header-01.png) · [Thread](screenshots/01-Tickets/t3-thread-02.png.png) · [Closed](screenshots/01-Tickets/t3-resolved-03.png.png) |
| **#04** | Network Printer Offline / Error (HP LaserJet 4001 - Sales) | High | Confirmed stale Standard TCP/IP port (`192.168.100.250`) timed out on ping; created a new TCP/IP port pointing to the printer's active IP, reassigned HP LaserJet 4001 - Sales, and restarted the stalled job. | [Header](screenshots/01-Tickets/t4-header-01.png) · [Thread](screenshots/01-Tickets/t4-thread-02.png) · [Closed](screenshots/01-Tickets/t4-resolved-03.png) |
| **#05** | Internet Down; Internal Shares Work (`john.cruz`) | High | Diagnosed via `ipconfig` and `ping` that `DESKTOP-1KNRB3J` had an invalid static Default Gateway (`192.168.100.254`); restored the valid gateway IP and verified ICMP connectivity to both gateway and `8.8.8.8`. | [Header](screenshots/01-Tickets/t5-header-01.png) · [Thread](screenshots/01-Tickets/t5-thread-02.png) · [Closed](screenshots/01-Tickets/t5-resolved-03.png) |
<a id="tier-1-tier-2-escalated-incident-it-support-network-team"></a>
### Tier 1 → Tier 2 Escalated Incident (IT Support → Network Team)

| Ticket | Scenario | Priority | Escalation & Resolution Summary | Images |
|---|---|---|---|---|
| **#06** | Site-Wide Network Outage (`169.254.x.x` APIPA) | Emergency | Tier 1 isolated APIPA addressing and `ipconfig /renew` timeouts on `DESKTOP-1KNRB3J` across multiple rebooted workstations, escalating to Network Team (Tier 2). Tier 2 confirmed `DHCPServer` stopped on `DC01` (Event ID 7036), restarted the service, and verified lease renewal. | [Header](screenshots/02-Escalation/escalation-01-header.png) · [T1 Handoff](screenshots/02-Escalation/escalation-02-handoff.png) · [T2 Fix](screenshots/02-Escalation/escalation-resolution.png) · [Closed](screenshots/02-Escalation/escalation-resolved.png) |

---
<a id="knowledge-base-kb-documentation"></a>
## Knowledge Base (KB) Documentation

To reduce repeat Tier 1 ticket volume and standardize internal troubleshooting, **5 Public end-user guides** and **1 Internal agent runbook** were authored.
<a id="public-account-access"></a>
### Public: Account & Access

1. How to Unlock Your Windows Account or Reset a Forgotten Password
2. Fixing "Access Is Denied" When Opening a Shared Network Folder
<a id="public-printing--network"></a>
### Public: Printing & Network

3. Clearing a Stuck Print Queue on Your Windows Computer
4. Troubleshooting a Printer Showing "Offline" or "Error - Printing"
5. What to Do When Websites Won't Load or Network Drives Won't Open
<a id="internal-agent-sop-runbook"></a>
### Internal: Agent SOP Runbook

6. Repairing the Active Directory Workstation Trust Relationship (`Test-ComputerSecureChannel -Repair`)
<a id="screenshots"></a>
### Screenshots

| Public Self-Service KB Articles |
|---|
| ![KB Article 1](screenshots/04-Knowledge-Base/kb-01-article.png) |
| ![KB Article 2](screenshots/04-Knowledge-Base/kb-02-article.png) |
| ![KB Article 3](screenshots/04-Knowledge-Base/kb-03-article.png) |
| ![KB Article 4](screenshots/04-Knowledge-Base/kb-04-article.png) |
| ![KB Article 5](screenshots/04-Knowledge-Base/kb-05-article.png) |

| Internal IT Runbooks |
|---|
| ![KB Article 6](screenshots/04-Knowledge-Base/kb-06-article.png) |
