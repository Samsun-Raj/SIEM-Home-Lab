# SIEM Home Lab — Brute-Force Attack Detection with Splunk

A self-built Security Information and Event Management (SIEM) home lab demonstrating end-to-end detection of a live brute-force authentication attack: attack simulation, log forwarding, correlation search, automated alerting, and a SOC-style dashboard.

**Author:** S Samsun Sundar Raj B.E — Cybersecurity Student, Systech Institute, Trichy

---

## Overview

This lab simulates a real brute-force login attack against a Windows Server and detects it using Splunk, covering the full pipeline a SOC analyst would be responsible for:

1. An attacker (Kali Linux) brute-forces SMB credentials against a victim (Windows Server).
2. The victim's Windows Security Auditing logs the failed logon attempts (Event ID 4625).
3. A Splunk Universal Forwarder ships those logs to a Splunk Enterprise indexer.
4. A correlation search flags the brute-force pattern.
5. A scheduled alert fires automatically when the pattern is detected.
6. A dashboard presents the detection visually, SOC-style.

## Architecture

| Role | Machine | IP Address | Function |
|---|---|---|---|
| Log collector / SIEM | Ubuntu Desktop | 192.168.17.10 | Splunk Enterprise server (web UI on port 8000) |
| Victim / target | Windows Server 2025 | 192.168.17.20 | Forwards Security log via Splunk Universal Forwarder |
| Attacker | Kali Linux | 192.168.17.30 | Runs NetExec / Hydra brute-force tooling |

All three VMs run in VMware Workstation Pro on a single laptop (16 GB RAM), on an isolated VMnet8 NAT network (`192.168.17.0/24`).

## Attack Simulation

```bash
nxc smb 192.168.17.20 -u Administrator -p /usr/share/wordlists/rockyou.txt --ignore-pw-decoding
```

NetExec (the modern successor to CrackMapExec) was used instead of Hydra, whose RDP and SMB modules failed against this Windows Server's modern SMB2/3 implementation. Along the way, a disabled **SMB-In** Windows Firewall rule was found and fixed (it was silently blocking SMB traffic even though a port scan showed 445/tcp as open), and a ~13-hour clock drift between the attacker and victim VMs was corrected so that timestamps could be correlated.

## Detection

Each failed SMB login generates Windows **Event ID 4625**, forwarded into Splunk's `main` index. The core detection search:

```spl
index=main EventCode=4625
| stats count by Account_Name, host
| where count > 5
```

This was saved as a scheduled alert (`*/5 * * * *`) named **"Possible Brute Force – Multiple Failed Logons"**.

## Dashboard

A four-panel SOC Monitoring dashboard was built in Splunk Dashboard Studio:

- **Failed Logons Over Time** — line chart
- **Top Accounts by Failed Logons** — bar chart
- **Total Failed Logons (24h)** — single value
- **Recent Failed Logon Events** — detail table

See `screenshots/07_soc_dashboard_final.png`.

## Findings

| Finding | Risk | Recommendation |
|---|---|---|
| SMB signing disabled on the Windows Server | Medium — enables SMB/NTLM relay attacks | Enable SMB signing via Group Policy |
| SMB-In firewall rule disabled by default | Low (lab-specific) | Audit default firewall rule state as part of hardening baseline |
| Administrator account exposed to network auth | High — high-value brute-force target | Rename/disable built-in Administrator; enforce lockout policy / MFA |
| No account lockout after repeated failures | High — unlimited brute-force attempts possible | Configure account lockout threshold |

Full detail, evidence, and lessons learned are in the reports under `docs/`.

## Repository Structure

```
siem-home-lab-splunk/
├── README.md
├── screenshots/    ← Splunk dashboards, search results, attack & fix evidence
├── queries/        ← SPL searches used for detection and dashboard panels
├── configs/        ← inputs.conf, outputs.conf, audit policy notes
└── docs/           ← final PDF reports (findings report + build log)
```

## Documents

- [`docs/SIEM_Home_Lab_Brute_Force_Detection_Report.pdf`](docs/SIEM_Home_Lab_Brute_Force_Detection_Report.pdf) — formal findings report: objective, architecture, attack, detection, alerting, dashboard, findings, lessons learned.
- [`docs/SIEM_Home_Lab_Step_By_Step_Build_Log.pdf`](docs/SIEM_Home_Lab_Step_By_Step_Build_Log.pdf) — chronological build diary covering every phase and command, start to finish.

## Tools Used

Splunk Enterprise · Splunk Universal Forwarder · NetExec · Hydra · Nmap · VMware Workstation Pro · Windows Server 2025 · Kali Linux
