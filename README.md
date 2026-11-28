🛡️ SOC/SOAR Lab — Security Monitoring, Threat Detection & Automated Incident Response

📌 Overview

This project focuses on the design and implementation of a virtualized Security Operations Center (SOC) combined with a Security Orchestration, Automation and Response (SOAR) platform.

The objective was to build an isolated cybersecurity laboratory capable of collecting security events, detecting suspicious activities across Linux and Windows systems, analyzing alerts, mapping detected techniques to MITRE ATT&CK, and automating an initial incident response workflow.

The project was developed as part of a Final Year Project (PFA) at EMSI Marrakech, in the context of an internship at Huawei Technologies – Rabat.

🎯 Objectives

* Build an isolated and reproducible virtual SOC environment.
* Centralize security events using Wazuh SIEM.
* Monitor Linux and Windows endpoints.
* Detect suspicious network activities using Suricata IDS.
* Improve Windows visibility through Sysmon.
* Simulate and analyze different attack scenarios.
* Map detected techniques to MITRE ATT&CK.
* Automate alert enrichment and notification using Shuffle SOAR.

🏗️ Architecture

The laboratory consists of four interconnected virtual machines running on VMware Workstation.

Virtual Machine	IP Address	Role
Wazuh Server	192.168.100.10	SIEM, Dashboard and SOAR host
Ubuntu Agent	192.168.100.20	Linux monitoring and Suricata IDS
Windows 11	192.168.100.30	Windows monitoring and Sysmon
Kali Linux	192.168.100.132	Controlled attack simulation

Architecture Workflow

       KALI LINUX
    Attack Simulation
           |
           v
   +------------------+
   | Linux / Windows  |
   |    Endpoints     |
   +------------------+
           |
           v
   +------------------+
   |      WAZUH       |
   |   SIEM / XDR     |
   | Event Collection |
   | Alert Detection  |
   +------------------+
           |
           v
   +------------------+
   |   SHUFFLE SOAR   |
   |     Webhook      |
   +------------------+
           |
           v
   +------------------+
   |    AbuseIPDB     |
   | Threat Intel.    |
   +------------------+
           |
           v
   +------------------+
   |  Email Alert     |
   |   SOC Analyst    |
   +------------------+

🧰 Technologies & Tools

Technology	Purpose
Wazuh 4.7.5	SIEM, log collection and security alert detection
Suricata 8.0.3	Network Intrusion Detection System
Sysmon 15.21	Advanced Windows event monitoring
Shuffle SOAR	Security workflow automation
AbuseIPDB	IP reputation and threat intelligence enrichment
MITRE ATT&CK	Attack technique classification
Kali Linux	Controlled security testing
Ubuntu Linux	Linux endpoint and network monitoring
Windows 11	Windows endpoint monitoring
VMware Workstation	Virtualized laboratory infrastructure
Docker	Container deployment for SOAR components

🔍 Attack Scenarios & Detection

Five controlled attack scenarios were simulated to evaluate the monitoring and detection capabilities of the laboratory.

#	Attack Scenario	Detection Component
1	SSH Brute Force	Wazuh
2	Nmap Port Scanning	Suricata / Wazuh
3	Suspicious PowerShell Execution	Sysmon / Wazuh
4	Netcat Reverse Shell	Wazuh
5	Failed SMB/IPC$ Authentication	Wazuh

Detected security events were investigated through the Wazuh dashboard and mapped to relevant MITRE ATT&CK techniques.

⚙️ SOAR Automation Workflow

A SOAR workflow was implemented using Shuffle and integrated with Wazuh through a webhook.

Automated response process:

1. Wazuh detects an SSH brute-force alert.
2. The alert is forwarded to Shuffle through a webhook.
3. Shuffle extracts the source IP address.
4. An API request is sent to AbuseIPDB.
5. The IP reputation information is retrieved.
6. An email notification is sent to the SOC team.

This workflow demonstrates automated alert enrichment and notification. It is an initial response mechanism, not a complete automated remediation process.

📊 Laboratory Results

The following metrics were observed during the laboratory experiments:

Metric	Observed Result
Total security alerts	5,000+
Monitored endpoints	2
Active Suricata rules	52,197
MITRE ATT&CK techniques identified	10
Scenarios with observed alerts	5/5
Wazuh-to-Shuffle webhook delay	Less than 5 seconds
Total detection-to-email workflow	Approximately 6 seconds

These measurements reflect the specific laboratory environment and do not represent production performance guarantees.

🔐 Security & Scope

This project was conducted in an isolated virtual laboratory for educational and defensive cybersecurity purposes.

All attack simulations were performed against controlled laboratory systems. The environment was designed to study security monitoring, threat detection, alert analysis and incident response automation.

👨‍💻 Project Team

Developed by:

* Ayoub LAAFAR
* Kaoutar MENACERA

Academic Supervisor: Saad Yasser CHADLI

Industry Supervisor: Xiang YANG

Academic Institution: EMSI Marrakech

Internship Organization: Huawei Technologies – Rabat

🚀 Key Skills Demonstrated

* Security Operations Center (SOC)
* SIEM Deployment and Configuration
* Security Event Monitoring
* Network Intrusion Detection
* Windows Endpoint Monitoring
* Threat Detection and Analysis
* MITRE ATT&CK Mapping
* SOAR Workflow Automation
* Threat Intelligence Enrichment
* Linux and Windows Administration
* Virtualized Cybersecurity Lab Management

📚 Documentation

The academic project report contains the complete methodology, comparative technology study, laboratory configuration, implementation details, attack simulations and experimental results.

⸻

Disclaimer: This repository is intended for educational and defensive cybersecurity research. All testing must be conducted in authorized and isolated environments.