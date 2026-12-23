# TechBiz-SOC-Analyst-Internship
# 🛡️ SOC Analyst Internship — TechBiz Academy

This repository documents my hands-on practical labs, technical reports, and defensive security exercises completed during my **SOC Analyst Internship** at **TechBiz Academy**.



<img width="591" height="719" alt="image" src="https://github.com/user-attachments/assets/04d08edd-62a1-4032-91bd-ad7ca8b2957d" />


---

## 📂 Weekly Tasks & Reports

### Week 1: Security Foundations, Networking & Lab Setup
| Task | Topic | Key Concepts & Practical Work | Report | Score |
| :--- | :--- | :--- | :--- | :--- |
| **Task 1** | **Cyber Security Intro & SOC Operations** | CIA Triad, Threat vs. Vulnerability vs. Risk, Red vs. Blue Team dynamics, L1–L3 SOC Tiers, TryHackMe (*Security Principles*, *Pentesting Fundamentals*) | [View Report](./Week-01-Foundations-and-Lab-Setup/Week1_Task1.pdf) | 10/10 |
| **Task 2** | **Networking Basics for Defenders** | 7-Layer OSI Model & Encapsulation, Common Network Ports & Protocols, DNS Resolution Hierarchy, TryHackMe (*What is Networking*, *Introductory Networking*, *DNS in Detail*) | [View Report](./Week-01-Foundations-and-Lab-Setup/Week1_Task2.pdf) | 10/10 |
| **Task 3** | **SOC Home Lab Setup** | Oracle VirtualBox deployment, Kali Linux & Windows 10 VM configuration, Bridged Networking, Windows Firewall ICMP rules, bidirectional connectivity testing, TryHackMe (*Windows Fundamentals 1*) | [View Report](./Week-01-Foundations-and-Lab-Setup/Week1_Task3.pdf) | 10/10 |

### Week 2: Linux, Windows Event Logs & Log Analysis Basics
| Task | Topic | Key Concepts & Practical Work | Report | Score |
| :--- | :--- | :--- | :--- | :--- |
| **Task 4** | **Linux Basics & Log Files (`/var/log`)** | Essential Linux CLI commands (`ls`, `grep`, `tail`), `/var/log` structure (`auth.log`, `syslog`, `cron.log`, `kern.log`), live authentication monitoring & failed login searches, TryHackMe (*Linux Fundamentals Pt1*, *Intro to Logs*) | [View Report](./Week-02-Linux-Windows-and-Log-Analysis/Week2_Task4.pdf) | 10/10 |
| **Task 5** | **Windows Logs & Event Viewer (Event IDs)** | Windows Event Viewer navigation, critical Security & System Event IDs (`4625`, `1102`, `4657`, `4688`, `41`), hands-on Event ID `4625` (failed logon) filtering & status code analysis, TryHackMe (*Windows Fundamentals 1*, *Investigating Windows*) | [View Report](./Week-02-Linux-Windows-and-Log-Analysis/Week2_Task5.pdf) | 10/10 |
| **Task 6** | **Understanding Logs & Log Analysis Basics** | Log categories (System, Security, Application, Network, Web Server), security baselining, Apache web server deployment & `access.log` analysis (normal `200` vs. reconnaissance `404` requests), TryHackMe (*Intro to Logs*, *Investigating Windows*) | [View Report](./Week-02-Linux-Windows-and-Log-Analysis/Week2_Task6.pdf) | 10/10 |

### Week 3: Malware, Threat Frameworks & Packet Analysis
| Task | Topic | Key Concepts & Practical Work | Report | Score |
| :--- | :--- | :--- | :--- | :--- |
| **Task 7** | **Malware Types & Common Attacks** | Malware families (Virus, Worm, Trojan, Ransomware, Spyware, Rootkit), mechanisms & SOC detection indicators for Phishing, DoS/DDoS, MITM, and Brute Force, TryHackMe (*Common Attacks*, *Vulnerabilities 101*) | [View Report](./Week-03-Threats-Frameworks-and-Wireshark/Week3_Task7.pdf) | 10/10 |
| **Task 8** | **Cyber Kill Chain + MITRE ATT&CK Intro** | 7-stage Lockheed Martin Cyber Kill Chain & defensive choke points, MITRE ATT&CK Tactics/Techniques, end-to-end phishing-to-exfiltration kill chain mapping | [View Report](./Week-03-Threats-Frameworks-and-Wireshark/Week3_Task8.pdf) | 7/10 |
| **Task 9** | **Network Traffic Analysis — Wireshark Basics** | Live packet capture on `eth0`, display filters (`dns`, `http`, `ip.addr`, `tcp.port`), layer-by-layer TCP/IP inspection of an HTTP `GET` packet & cleartext traffic risks, TryHackMe (*Network Traffic Basics*, *Traffic Analysis Essentials*) | [View Report](./Week-03-Threats-Frameworks-and-Wireshark/Week3_Task9.pdf) | 10/10 |

### Week 4: SIEM Foundations, Splunk Ingestion & Monitoring
| Task | Topic | Key Concepts & Practical Work | Report | Score |
| :--- | :--- | :--- | :--- | :--- |
| **Task 10** | **What is SIEM? + Install Splunk** | SIEM architecture (collection, correlation, alerting, dashboards), Splunk Free lab deployment & dashboard verification, TryHackMe (*Introduction to SIEM*) | [View Report](./Week-04-SIEM-Splunk-Monitoring/Week4_Task10.pdf) | 10/10 |
| **Task 11** | **Ingest Logs into SIEM + Basic Searches** | Log ingestion into Splunk, SPL search queries, time-range filtering & failed-login counts, TryHackMe (*Introduction to SIEM*) | [View Report](./Week-04-SIEM-Splunk-Monitoring/Week4_Task11.pdf) | 10/10 |
| **Task 12** | **SIEM Dashboards & Alerts** | Multi-panel Splunk dashboard visualizations, threshold-based alert rule configuration & trigger testing, TryHackMe (*Introduction to SIEM*) | [View Report](./Week-04-SIEM-Splunk-Monitoring/Week4_Task12.pdf) | 10/10 |

### Week 5: Phishing Analysis, Threat Intelligence & Incident Detection
| Task | Topic | Key Concepts & Practical Work | Report | Score |
| :--- | :--- | :--- | :--- | :--- |
| **Task 13** | **Phishing Email Analysis** | Email header analysis (`From`, `Return-Path`, `SPF`/`DKIM`), spoofing & social engineering red flags, safe URL inspection via VirusTotal, final verdict reporting, TryHackMe (*Phishing Analysis Fundamentals*) | [View Report](./Week-05-Phishing-ThreatIntel-and-Incident-Detection/Week5_Task13.pdf) | 10/10 |
| **Task 14** | **Threat Intelligence & IOCs** | IOC types (IPs, domains, URLs, file hashes), IP reputation checks on AbuseIPDB, hash lookups on VirusTotal, evidence-based verdicts, TryHackMe (*Threat Intelligence Tools*, *Intro to Cyber Threat Intel*) | [View Report](./Week-05-Phishing-ThreatIntel-and-Incident-Detection/Week5_Task14.pdf) | 10/10 |
| **Task 15** | **Incident Detection — Investigate an Attack in Logs** | Detecting failed-login/brute-force spikes (`Event ID 4625`), identifying source IPs & attempt counts, checking for correlated successes (`Event ID 4624`), building an attack timeline, TryHackMe (*Investigating Windows*, *Juicy Details*) | [View Report](./Week-05-Phishing-ThreatIntel-and-Incident-Detection/Week5_Task15.pdf) | 10/10 |

### Week 6: Incident Response, Live Alert Triage & Capstone
| Task | Topic | Key Concepts & Practical Work | Report | Score |
| :--- | :--- | :--- | :--- | :--- |
| **Task 16** | **Incident Response Process (NIST Phases)** | 6 NIST IR phases, short- vs. long-term containment, L1-to-L2 escalation criteria, May 2017 NHS WannaCry case study, TryHackMe (*Introduction to SIEM*) | [View Report](./Week-06-Incident-Response-and-Capstone/Week6_Task16.pdf) | 10/10 |
| **Task 17** | **Hands-on Investigation (LetsDefend)** | Alert **SOC336** (EventID 314, CVE-2025-21298 RTF/OLE RCE) triage, VirusTotal enrichment, `OUTLOOK.EXE` → `cmd.exe` → `regsvr32.exe` analysis, host containment & True Positive closure, TryHackMe (*SOC L1 Alert Triage*) | [View Report](./Week-06-Incident-Response-and-Capstone/Week6_Task17.pdf) | 10/10 |
| **Task 18** | **CAPSTONE — Full Incident Investigation + Report** | End-to-end investigation of Alert **SOC338** (EventID 316, Lumma Stealer via ClickFix), telemetry timeline, defanged IOCs, MITRE ATT&CK mapping, recommendations & True Positive closure | [View Report](./Week-06-Incident-Response-and-Capstone/Week6_Task18-Capstone.pdf) | 10/10 |

---

## 🛠️ Tools & Platforms Used
**Virtualization:** Oracle VirtualBox
* **Operating Systems:** Kali Linux, Windows 10
* **SIEM & Querying:** Splunk Free, SPL (Search Processing Language)
* **SOC Simulation & Training:** LetsDefend, TryHackMe
* **Threat Intelligence & Analysis:** VirusTotal, AbuseIPDB, Email Header Analysis (`SPF`/`DKIM`)
* **Packet & Network Analysis:** Wireshark, `ping`, `ipconfig`, `ip`, Windows Defender Firewall
* **Log Analysis & Services:** Linux CLI (`grep`, `tail`), Windows Event Viewer, Apache HTTP Server (`apache2`)
* **Frameworks:** MITRE ATT&CK, Lockheed Martin Cyber Kill Chain, NIST SP 800-61
---
