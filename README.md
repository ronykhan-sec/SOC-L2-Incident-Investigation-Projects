# SOC L2 Incident Investigation Projects

A collection of practical cybersecurity investigation projects focused on SOC Level 2 incident analysis across endpoint, Microsoft cloud, AWS, and Active Directory environments.

These projects document hands-on investigations based on authorized TryHackMe labs and practical security scenarios. Each project focuses on examining available logs and evidence, identifying suspicious activities, understanding the affected accounts or systems, and documenting investigation findings.

## 🎯 Project Objectives

- Investigate security incidents using available logs and evidence.
- Identify suspicious authentication and account activities.
- Analyze endpoint, identity, cloud, and Windows security events.
- Determine affected users, devices, and systems where evidence is available.
- Correlate relevant events to understand incident activity.
- Document findings accurately without making unsupported conclusions.

## 📁 Projects

### Project 1: Phishing Attack Investigation

Investigate a phishing-based malware incident by examining attachment downloads, execution activity, and endpoint evidence.

**Topics Covered:**
- Phishing attachment investigation
- Attachment download and execution
- Endpoint process activity
- Suspicious PowerShell execution
- Suspicious DNS activity
- Identifying affected devices
- Host isolation and attachment quarantine

[View Project 1](Project-1-Phishing-Attack-Investigation.md)

### Project 2: Microsoft Cloud Account Compromise Investigation

Investigate suspicious account activities across Microsoft Entra ID and Microsoft 365 using identity and audit logs.

**Topics Covered:**
- Entra ID Sign-in Logs
- Failed and successful sign-in investigation
- Entra ID Audit Logs
- Password reset and security information registration
- Microsoft 365 Unified Audit Logs
- Exchange Online activity
- Suspicious inbox rule investigation
- Email activity analysis

[View Project 2](Project-2-Microsoft-Cloud-Account-Compromise.md)

### Project 3: AWS Authentication and IAM Investigation

Investigate AWS authentication, access key usage, S3 activity, IAM role activity, and identity-related changes.

**Topics Covered:**
- AWS Console Login investigation
- Failed authentication attempts
- IAM access key activity
- S3 object access and activity
- AWS service usage analysis
- AssumeRole investigation
- IAM access key and policy changes
- CloudTrail log investigation

[View Project 3](Project-3-AWS-Authentication-and-IAM-Investigation.md)

### Project 4: Active Directory SMB Lateral Movement Investigation

Investigate suspicious SMB share access and related Windows security events in an Active Directory environment.

**Topics Covered:**
- SMB lateral movement
- Windows administrative shares
- SMB share access investigation
- Windows Event ID 5140 and 5145
- Suspicious account and host identification
- Service installation event investigation
- Windows Event ID 7045
- Splunk-based event analysis

[View Project 4](Project-4-SMB-Lateral-Movement-Investigation.md)

## 🛠️ Tools and Technologies

Tools and log sources used in the projects include:

- **SIEM:** Splunk
- **Identity and Cloud:** Microsoft Entra ID, Microsoft 365, AWS
- **AWS Logging:** CloudTrail
- **Endpoint and Windows Logs:** Process activity and Windows Security/System events
- **Lab Platform:** TryHackMe

The specific tools and log sources are documented within each project.

## 📋 Investigation Documentation

Each project documents the relevant practical investigation details, including:

- Investigation objectives
- Lab environment
- Relevant log sources
- Investigation queries and steps
- Evidence and findings
- Affected accounts, devices, or systems where identified
- Investigation conclusions

Response actions are included only where they were confirmed in the practical investigation.

## 🧪 Practical Environment

The projects are based on TryHackMe practical rooms and authorized cybersecurity lab environments.

All investigations are conducted for educational purposes.

---

**Focus:** SOC Level 2 | Incident Investigation | Security Log Analysis | Cloud Security | Active Directory

**GitHub:** [ronykhan-sec](https://github.com/ronykhan-sec)
