# 🛡️ CodeSOC-Analyst-Journey
<p align="center">
  <img src="https://img.shields.io/badge/Role-Junior%20SOC%20Analyst-blue?style=for-the-badge&logo=checkpoint" alt="Role">
  <img src="https://img.shields.io/badge/Environment-Kali%20Linux%20%7C%20Ubuntu-purple?style=for-the-badge&logo=linux" alt="Environment">
  <img src="https://img.shields.io/badge/SIEM-Splunk%20Enterprise%20%7C%20Cloud-black?style=for-the-badge&logo=splunk" alt="SIEM">
  <img src="https://img.shields.io/badge/Status-Active%20Triage-green?style=for-the-badge" alt="Status">
</p>
---
## 👩‍💻 About Me
I am **Sonia Mansha**, a DevSecOps & Cybersecurity Graduate actively transitioning into a **SOC Analyst** role. This repository serves as my comprehensive, hands-on engineering journal—documenting everything from enterprise-grade SIEM deployments and raw log analysis to packet-level forensics and defensive automation.
* **Target Goal:** Secure a Junior SOC Analyst role in the international cybersecurity market.
* **Core Focus:** Threat Detection, Log Correlation, Packet Analysis, and Incident Response Playbooks.
---
## 🗺️ Specialized SOC Training Roadmap
Following a rigorous, multi-phase blue team curriculum mapping directly to enterprise SOC operations.

| Phase | Focus Area | Core Technologies | Status |
| :--- | :--- | :--- | :--- |
| **01** | Cybersecurity & Advanced Enterprise Networking | TCP/IP, OSI, Wireshark, TShark, Subnetting | ✅ Done |
| **02** | Endpoint Security, Logging & EDR Architecture | Windows Events, Sysmon, Linux Auditd, EDR | 🔄 In Progress |
| **03** | SIEM Engineering & Advanced Log Analysis | Splunk Enterprise, SPL, Regex, Data Parsing | 🔄 In Progress |
| **04** | Threat Intelligence & Framework Mapping | MITRE ATT&CK, Cyber Kill Chain, Diamond Model | 🔄 In Progress |
| **05** | Real-World Incident Response & Network Forensics | PCAP Analysis, Snort/Suricata, Playbooks | 🔄 Building |
| **06** | Capstone Projects & Enterprise Portfolio | TriageAI Dev, Live Splunk Dashboards | 🔄 Building |
| **07** | Market Readiness & Technical Technical Drills | Blue Team Labs, Mock Triage, CV Hardening | ⏳ Upcoming | ---
## 📚 Deep-Dive Technical Learning
### 🌐 1. Advanced Networking & Traffic Forensics
Moving beyond theory into deep packet inspection (DPI) and network-layer defense:
* **Protocol Analysis:** Deep dissection of TCP (Three-Way Handshake, Flag Triage), UDP, DNS (Exfiltration tracking), HTTP/S, and DHCP.
* **Traffic Inspection:** Extracting artifacts from `.pcap` and `.pcapng` files using **Wireshark** display filters and **TShark** CLI parsing.
* **Network Security Monitoring (NSM):** Analyzing alerts from Intrusion Detection/Prevention Systems (**Snort / Suricata**).
* **Defensive Indicators:** Detecting anomalous traffic patterns, beaconing, port scanning, and unauthorized data tunneling.
### 🔍 2. Enterprise SIEM (Splunk Architecture)
Deploying, configuring, and querying Splunk environments to turn raw logs into actionable threat intelligence:
* **Deployment Models:** Experience standing up local **Splunk Enterprise** environments on Linux and managing **Splunk Cloud Trials**.
* **Data Ingestion Engineering:** Configuring Universal Forwarders (UF), defining custom indexers, and managing source types (`WinEventLog`, `linux_secure`, `syslog`).
* **Advanced SPL Execution:** Building robust Search Processing Language queries utilizing subsearches, `eval`, `stats`, `transaction`, and regular expressions (`rex`).
* **Content Creation:** Architecting real-time security alerts, correlation rules, and incident triage dashboards.
### 🪟 3. Endpoint Security & Host Forensics
Monitoring OS internals to capture malicious execution on endpoints:
* **Windows Security Logs:** Expert monitoring of high-signal Event IDs:
  * `4624` / `4625` (Successful/Failed Logins via different Logon Types like Type 3 Network or Type 10 RDP).
  * `4688` (Process Creation tracking with command-line logging enabled).
  * `4648` (Explicit credential utilization).
  * `4720` (User account creation anomalies).
* **Advanced Endpoint Auditing:** Utilizing **Microsoft Sysmon** (System Monitor) for tracking Event ID 1 (Process Creation), Event ID 3 (Network Connections), and Event ID 11 (File Create).
* **Linux Auditing Ecosystem:** Parsing `/var/log/auth.log`, `/var/log/syslog`, and mastering `journalctl` to hunt for unauthorized root privilege escalations (`sudo` misuses) and malicious SSH brute forcing.
### ⚔️ 4. Threat Intel & Framework Mapping
Adopting an attacker’s mindset to construct robust defense-in-depth strategies:
* **MITRE ATT&CK Matrix:** Mapping observed log patterns to specific Tactics, Techniques, and Procedures (TTPs).
* **Threat Methodology:** Utilizing the **Cyber Kill Chain** and **Diamond Model of Intrusion Analysis** to contextualize sophisticated persistent threats.
* **Threat Intel Integration:** Utilizing Open Source Intelligence (OSINT) platforms like VirusTotal, AbuseIPDB, and AlienVault OTX during alert enrichment.
---
## 🔧 Tools & Technologies Portfolio

| Tool / Framework | Category | Use-Case | Proficiency |
| :--- | :--- | :--- | :--- |
| **Splunk Enterprise / Cloud** | SIEM | Data Ingestion, Aggregation & Dashboarding | 🟡 Intermediate |
| **Wireshark / TShark** | Network Forensics | Deep Packet Inspection & Stream Carving | 🟡 Intermediate |
| **Kali Linux / Ubuntu** | Operating Systems | Security Lab Administration & Scripting | 🟢 Advanced |
| **Windows Event Viewer / Sysmon** | Endpoint Detection | Host-Level Telemetry & Event Triage | 🟢 Advanced |
| **Snort / Suricata** | NIDS / NIPS | Network Signature-Based Alerting | 🔄 Learning |
| **MITRE ATT&CK** | Threat Intel Framework | Adversary Mapping & Detection Engineering | 🟡 Intermediate |
| **VirtualBox** | Virtualization | Multi-OS Hypervisor Lab Management | 🟢 Advanced |
| **Git / GitHub** | Documentation | Version Control & SOC Documentation Architecture | 🟢 Advanced |

---
## 📂 Repository Architecture
```text
CodeSOC-Analyst-Journey/
│
├── 📁 Splunk/
│   ├── SPL-Queries-Master.md   # Production-ready SPL hunting queries
│   ├── Splunk-Setup-Notes.md   # Deployment, architecture & troubleshooting
│   └── Projects/               # Real-world SIEM log investigations
│
├── 📁 Network-Forensics/
│   ├── Wireshark-Filters.md    # Advanced packet capture display filters
│   ├── PCAP-Analysis-Labs.md   # Packet-level malware analysis walk-throughs
│   └── IDS-Signatures/         # Custom Snort/Suricata alerting rules
│
├── 📁 Endpoint-Monitoring/
│   ├── Windows-Sysmon-Logs.md  # Sysmon hunting & Windows Event ID matrix
│   └── Linux-Audit-Sec.md      # Linux log auditing, logrotate & journalctl
│
├── 📁 Threat-Intel-Mapping/
│   └── MITRE-ATT&CK-Hunting.md # Threat hunting guides mapped to TTPs
│
├── 📁 Incident-Response/
│   └── Playbooks/              # Phishing, Brute Force & Ransomware playbooks
│
└── README.md                   # Repository Master Manifesto ---

### 📂 PART 3 (Aakhri hissa, isko sabse end me paste kar dein)

```markdown
---

## 🧪 Advanced SPL & Logic — Blue Team Reference

### 🟢 Foundational Telemetry Check
```spl
index=* sourcetype=WinEventLog | stats count by EventCode, sourcetype | sort -count Authentication Aggregation (Brute Force Hunting) 
index=security EventCode=4625 
| stats count, values(TargetUserName) as targeted_users, values(IpAddress) as source_ips by _time
| where count > 5
 Advanced Command-Line Obfuscation Tracking (Process Hunting)
index=windows_logs EventCode=4688 (CommandLine=*powershell* OR CommandLine=*cmd*) (CommandLine=*-enc* OR CommandLine=*-nop* OR CommandLine=*downloadstring*)
| table _time, Computer, NewProcessName, CommandLine, SubjectUserName
 Enterprise Lab Projects (In Progress)
1. 🔐 Multi-Tier Splunk Query Engineering
Objective: Developed, tested, and optimized security analytics rules within Splunk.
Outcome: Created dashboards to parse raw firewall logs, monitor internal tracking indexes, and build automated timecharts isolating authentication trends.
Status: ✅ Complete
2. 🪟 Windows Event & Sysmon Deep Investigation
Objective: Modeled localized attacker behaviors (privilege escalation, persistence mechanisms) in a Windows sandbox environment.
Outcome: Traced malicious executions from raw Event Viewer data, isolating specific system log codes indicating unauthorized registry additions.
Status: ✅ Complete
3. 🐧 Linux Server Hardening & Log Forensic Audit
Objective: Configured audit daemons on a Linux environment to log high-risk administrator actions.
Outcome: Extracted SSH footprint records from /var/log/auth.log to track brute force indicators and anomalous remote connections.
Status: ✅ Complete
4. 🤖 TriageAI — Intelligent SOC Alert Fatigue Reducer
Objective: Developing a modern DevSecOps-aligned automation tool utilizing contextual large language analysis engines.
Outcome: Built to autonomously parse SIEM alerts, enrich artifacts via OSINT APIs (VirusTotal), and generate high-fidelity severity scores for Tier 1 international SOC shifts.
Status: 🔄 In Development
📅 30-60-90 Day Tactical Action Plan
Days 1-30: Core Mastery ✅
[x] Deep dive into advanced networking models (TCP handshakes, flag states).
[x] Master native OS audit logging mechanisms (Windows Events & Linux syslog).
[x] Configure standalone SIEM installations and master baseline SPL filtering.
[x] Author technical breakdowns of basic log tracking methodologies.
Days 31-60: Detection Engineering 🔄
[ ] Integrate Sysmon configurations into lab endpoints for deep process tracking.
[ ] Conduct thorough network analysis using Wireshark display filters on raw .pcap files.
[ ] Map alert logs directly to the MITRE ATT&CK Enterprise Matrix.
[ ] Complete specialized TryHackMe Blue Team / SOC Level 1 pathways.
[ ] Transition from basic SPL queries to advanced regular expression extraction (rex) and multi-index transactions.
Days 61-90: Enterprise Readiness ⏳
[ ] Author 3 comprehensive Incident Response write-ups based on mock enterprise compromises.
[ ] Finalize development of TriageAI with full pipeline testing.
[ ] Organize professional incident response playbooks for common attack vectors (Phishing, Ransomware).
[ ] Refactor professional technical assets (CV, GitHub Presentation, LinkedIn Portfolio).
[ ] Initiate rigorous mock technical interview drills.
🔥 Technical Challenges Overcome
Operational ObstacleDiagnostic Root CauseEngineered Resolution
Splunk Disk Space Bounds (Kali VM)Storage threshold breach on primary partition.Migrated workflow parameters over to persistent Splunk Cloud Trial infrastructure.
Filesystem Corruption (initramfs)Unexpected VM shutdown causing volume structure fault.Dropped to root shell, localized block volumes, and safely repaired mapping layout utilizing fsck /dev/mapper/kalilinux--vg-root.
Splunk PID Subsystem LockoutOrphaned process locking configurations post-crash.Manually purged the stale lockfile indicator (splunkd.pid) and safely recycled the daemon environment.
Linux NetworkManager DisruptionInterface configuration conflict inside virtual lab.Flushed network caching rules and forced runtime state sync using systemctl restart NetworkManager.
SPL Queries: From Structural Baselines to Advanced Logic
🔗 Windows Event Logs: The Foundation of Host-Level SOC Audits
🔗 Linux Log Analysis: Inspecting Telemetry for Indicators of Compromise
🎯 Active Professional Mission
To leverage a strong foundation in DevSecOps pipeline security along with deep blue team telemetry engineering to add immediate, rigorous monitoring value to an international Security Operations Center. Committed to rapid response execution, vigilant alert validation, and building defensive logic.
📬 Interconnect With My Lab
LinkedIn: Sonia Mansha
GitHub: @sonia-sonia2
Email: soniamansha099@gmail.com
🌟 If you find this defensive security blueprint or my learning journey valuable, please drop a star on this repositor
