# SOC L2 Incident Investigation & Response Projects

A collection of practical cybersecurity projects focused on Security Operations Center (SOC) Level 2 incident investigation, security monitoring, digital forensics, and incident response across enterprise environments.

This repository covers a range of security incidents and attack scenarios, including phishing-based malware infections, Microsoft Entra ID and Microsoft 365 account compromises, AWS IAM security incidents, and Active Directory initial access attacks.

The projects demonstrate practical investigation techniques using security logs, endpoint telemetry, identity records, cloud audit trails, and network evidence to identify suspicious activities, determine the scope and impact of incidents, investigate root causes, and carry out appropriate response procedures.

The primary focus is on developing hands-on SOC L2 skills through practical investigations, evidence analysis, incident handling, containment, eradication, and recovery.

🎯 Project Objectives

- Gain practical experience in cybersecurity incident investigation.
- Investigate phishing attacks and malware infections.
- Analyze email, endpoint, network, and cloud security logs.
- Identify compromised users, devices, and systems.
- Understand incident scope, impact, and root cause.
- Perform containment, eradication, and recovery.
- Document investigation findings and incident reports.

📁 Projects

# Project 1: Phishing Attack Investigation & Incident Response

Investigate a phishing-based malware incident, from the initial email delivery to endpoint compromise and incident recovery.

Topics Covered:

- Phishing Email Investigation
- Email Header Analysis
- Malicious Attachment Investigation
- File Download and Execution Analysis
- Endpoint Investigation
- Process and Network Activity Analysis
- Scope and Impact Assessment
- Containment, Eradication, and Recovery


# Project 2: Microsoft Cloud Account Compromise Investigation

Investigate suspicious identity and account activities across Microsoft Entra ID and Microsoft 365.

Topics Covered:

- Entra ID Sign-in Logs
- Entra ID Audit Logs
- Human, Workload, and Device Identity
- MFA and Security Information Changes
- Exchange Online Audit Logs
- Suspicious Inbox Rules
- SharePoint and OneDrive File Activities
- Account Compromise Investigation


# Project 3: AWS IAM Security Investigation

Investigate suspicious authentication and identity-related activities within AWS environments.

Topics Covered:

- AWS Console Login Investigation
- IAM User and Access Key Abuse
- Temporary Security Credentials
- AssumeRole Investigation
- Role Chaining
- IAM User, Role, and Policy Changes
- CloudTrail Log Investigation


# Project 4: Active Directory Initial Access Investigation

Investigate suspicious activities involving common enterprise initial access points.

Topics Covered:

- IIS Web Server Investigation
- Web Scanning and Exploitation Attempts
- Web Shell Investigation
- Exchange OWA Credential Attacks
- Password Brute Force and Spraying
- VPN and NPS Authentication Investigation
- Post-Authentication Activity


🛠️ Tools & Technologies

Tools may vary depending on the investigation scenario and available lab environment.

# Category| Tools
SIEM | Splunk, Wazuh, Microsoft Sentinel
Endpoint Monitoring | Sysmon, Microsoft Defender for Endpoint
Email Analysis | Thunderbird, PhishTool
Threat Intelligence| VirusTotal
Cloud Investigation | Microsoft Entra ID, Microsoft 365, AWS CloudTrail
Network Analysis | Wireshark, Zeek
Operating Systems | Windows, Linux
Lab Platforms | TryHackMe

🔄 Incident Response Lifecycle

The projects follow practical incident response principles:

1. Preparation – Understand the environment, tools, and response procedures.
2. Detection & Analysis – Investigate alerts, examine logs, and validate suspicious activities.
3. Containment – Limit the attacker's access and prevent further damage.
4. Eradication – Remove malware, persistence mechanisms, and unauthorized access.
5. Recovery – Restore affected systems and verify their security.
6. Post-Incident Activity – Document findings, identify root causes, and record lessons learned.

📋 Investigation Documentation

Each project aims to include:

- Incident Scenario
- Investigation Objectives
- Lab Environment and Tools
- Practical Investigation Exercises
- Relevant Log Sources
- Evidence and Findings
- Attack Timeline
- Scope and Impact Assessment
- Root Cause Analysis
- Incident Response Actions
- Final Incident Report
- References

🧪 Practical Environment

Practical investigations will primarily use TryHackMe rooms, cybersecurity lab environments, and authorized sample datasets.

Where necessary, additional hands-on exercises may be performed using self-hosted lab environments.

All investigations are conducted for educational purposes in authorized environments.

📚 Learning Resources

- "TryHackMe" (https://tryhackme.com/)
- "MITRE ATT&CK" (https://attack.mitre.org
---

Focus: SOC Level 2 | Incident Investigation | Incident Response
