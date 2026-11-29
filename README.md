# 🛡️ SOC Analyst Home Lab — Incident Investigation Portfolio

A structured series of hands-on **Tier-1 Security Operations Center (SOC)** investigations conducted in an isolated VirtualBox lab environment. This series progresses from foundational Windows host & network telemetry analysis to full-stack **Wazuh SIEM** deployment, threat detection, root-cause gap analysis, and endpoint containment.

---

## 🏗️ Lab Environment & Tooling
- **SIEM & Log Management:** Wazuh v4.9.2 (Manager, Indexer, Dashboard)
- **Endpoints:** Windows 10 Pro (`DESKTOP-VN6V3MJ` / `WIN-ENDPOINT-01`), Kali Linux (`10.0.2.15`)
- **Host & Network Telemetry:** Windows Security Event Logs (`4625`, `4624`), Sysmon (`Event ID 1`, `Event ID 3`), PowerShell Operational Logs (`Event ID 4104`), Windows Defender Firewall Logs (`pfirewall.log`)
- **Simulation & Containment:** Nmap, THC-Hydra v9.7, PowerShell, Windows Defender Firewall, Local Security Policy

---

## 📂 Incident Investigation Series (Day 01 – Day 05)

| Day | Investigation Title | Telemetry & Tools | MITRE ATT&CK® Context | Report |
| :--- | :--- | :--- | :--- | :--- |
| **01** | **Failed Login Detection & Correlation** | Windows Security Logs (`Event ID 4625`, `4624`), Logon Type `2`, Status `0xC000006D` / `0xC000006A` | `TA0006` / `T1110.001` *(Password Guessing)* | [View PDF](./reports/Day_01_Failed_Login_Detection_Investigation.pdf) |
| **02** | **Port & Service Discovery Investigation** | Nmap TCP Connect Scan, Sysmon `Event ID 3`, Windows Firewall Dropped-Packet Log (`pfirewall.log`) | `TA0043` / `T1046` *(Network Service Scanning)* | [View PDF](./reports/Day_02_Port_Service_Discovery_Investigation.pdf) |
| **03** | **PowerShell Activity Detection & Investigation** | Sysmon `Event ID 1`, PowerShell Script Block Logging (`Event ID 4104`), Registry Audit | `TA0002` / `T1059.001` *(PowerShell)* | [View PDF](./reports/Day_03_PowerShell_Activity_Detection_Investigation.pdf) |
| **04** | **Suspicious Process Detection & Process-Tree Analysis** | Sysmon `Event ID 1`, Baseline vs. Anomaly (`explorer.exe` vs. `cmd.exe -> notepad.exe`), SHA-256 & PID Correlation | `TA0002` / `T1059.003` *(Windows Command Shell)* | [View PDF](./reports/Day_04_Suspicious_Process_Detection_Investigation.pdf) |
| **05** | **RDP Brute-Force Detection, Triage & Containment** | Wazuh SIEM v4.9.2 (`Rule 60122`), Event `4625` (`NTLM` / `%%2313`), THC-Hydra, Firewall & Account Lockout Hardening | `TA0006` / `T1110.001` *(Password Guessing)* | [View PDF](./reports/Day_05_RDP_Brute_Force_Detection_Investigation.pdf) |

---

## 🔍 Key Investigative & Detection Engineering Highlights
- **Telemetry Gap Remediation (Day 02 & Day 03):** Identified missing network and script-block visibility during initial triage; enabled Windows Firewall dropped-packet logging and PowerShell Script Block Logging (`Event ID 4104`) to capture full command execution context.
- **Process Tree & Context Baselining (Day 04):** Demonstrated why legitimate binaries (`notepad.exe`, verified via SHA-256) require parent-child process tree reconstruction (`explorer.exe -> cmd.exe -> notepad.exe`) rather than filename-only triage.
- **End-to-End SIEM Incident Response (Day 05):** Deployed and tuned Wazuh v4.9.2, detected simulated RDP brute-force activity (`10.0.2.15 -> 10.0.2.4:3389`), performed root-cause analysis on NLA handshake drops vs. `Rule 60204` thresholds, and executed firewall blocking and account lockout hardening.

---

**Analyst:** Malindu Oshan Chandrarathne | [Portfolio](https://malinduoshan.me) | [LinkedIn](https://www.linkedin.com/in/malindu-oshan-b6a38924b)
