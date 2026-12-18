# Project 1 — Phishing Attack Investigation & Incident Response

## 1. Introduction

This project demonstrates a practical SOC Level 2 investigation of a phishing-based malware incident. The investigation follows a simulated enterprise scenario in which a malicious email is delivered to an organization, its attachment is downloaded on multiple endpoints, and the attachment is executed on one endpoint.

The project focuses on identifying the phishing email, tracing attachment downloads, determining whether the file was executed, investigating endpoint activity, assessing the incident scope, and documenting appropriate incident response actions.

The workflow is based on the **TryHackMe — Incident Response Fundamentals** practical exercise. The lab provides a simulated environment and endpoint response actions. Any action described as a recommendation rather than an action available in the lab is clearly identified as proposed.

## 2. Objectives

By completing this project, an analyst should be able to:

- Identify and assess a suspected phishing email.
- Identify the sender and the threat vector.
- Determine which endpoints downloaded a suspicious attachment.
- Distinguish between a file being downloaded and a file being executed.
- Investigate endpoint process activity and a basic process timeline.
- Identify suspicious PowerShell execution and DNS activity.
- Determine the scope of the incident and prioritize affected endpoints.
- Apply containment actions, including endpoint isolation and file quarantine.
- Plan eradication and recovery activities.
- Produce an incident report supported by evidence.

## 3. Prerequisites

Recommended knowledge:

- Basic email and phishing concepts.
- Basic Windows process concepts.
- Understanding of security events, alerts, and incidents.
- Familiarity with the incident response lifecycle.
- Basic understanding of endpoint detection and response (EDR).

## 4. Lab Environment and Tools

### Lab environment

- Platform: TryHackMe
- Room: Incident Response Fundamentals
- Exercise: Phishing incident response practical
- Environment: Simulated organization with multiple endpoints and an EDR-style investigation interface.

### Tools and data sources

The practical exercise uses the simulated website and endpoint interface provided by TryHackMe. In a real SOC environment, comparable evidence may be collected from:

| Tool / Data source | Investigation purpose |
|---|---|
| Email security gateway / email logs | Identify recipients, sender, delivery status, and message details |
| Email headers and message body | Assess sender authenticity, routing, URLs, and attachment details |
| EDR | Review endpoint alerts, process activity, file activity, and network telemetry |
| Windows event logs / Sysmon | Correlate process creation and other endpoint events, when configured |
| SIEM | Correlate email and endpoint evidence across multiple systems |
| Antivirus | Detect or quarantine known malicious files |
| DNS / network logs | Investigate suspicious domain lookups and outbound connections |
| File hash / reputation services | Support file identification and reputation checks |

**Note:** The transcript does not establish that every tool listed above was used in the TryHackMe practical. They are included as real-world equivalents and possible data sources, not as claims about completed lab work.

## 5. Incident Scenario

An organization receives a suspicious email from a sender identified in the lab as **Jeff Johnson**. The email contains a malicious attachment.

The attachment is downloaded on multiple endpoints. The investigation must establish which devices downloaded the file and which device actually executed it.

The lab scenario, as described in the walkthrough, produces the following high-level findings:

- The suspicious email sender is identified as Jeff Johnson.
- The threat vector is a malicious email attachment.
- Three endpoints downloaded the attachment.
- One endpoint executed the attachment.
- The executed file is associated with suspicious PowerShell activity and a suspicious DNS query in the endpoint timeline.
- The two endpoints where the file was not executed require file quarantine/removal as a preventive response.
- The endpoint where execution occurred requires isolation and deeper investigation.

These are the findings reported in the walkthrough. In a real investigation, each finding should be validated against the available email, endpoint, and network records.

## 6. Investigation Workflow

### Exercise 1 — Phishing Email Investigation

**Objective:** Identify the suspicious email and establish the initial threat vector.

Tasks:

1. Locate the email associated with Jeff Johnson in the lab.
2. Record the sender and relevant recipient information available in the interface.
3. Inspect the email subject, body, and attachment.
4. Determine whether the attachment is expected and whether the message is legitimate.
5. Record the suspected threat vector.

Questions to answer:

- Who was the sender?
- What made the email suspicious?
- Did the email contain an attachment?
- What was the threat vector?

Evidence to record:

| Evidence field | Finding |
|---|---|
| Sender | Jeff Johnson |
| Threat vector | Malicious email attachment |
| Attachment name | Record the exact name shown in the lab |
| Recipients | Record from the lab, if available |
| Email subject | Record from the lab, if available |
| Delivery time | Record from the lab, if available |

**Analyst note:** A sender display name alone does not prove who actually sent an email. In a real investigation, inspect the full headers, sending infrastructure, authentication results (SPF, DKIM, and DMARC), URLs, and attachment details where available.

### Exercise 2 — Attachment Download Investigation

**Objective:** Identify all endpoints that downloaded the malicious attachment.

Tasks:

1. Open the endpoint or host view in the lab.
2. Search for the attachment or its associated file indicator.
3. Identify every host where the file was downloaded.
4. Record the host name and the file status shown by the lab.
5. Separate endpoints where the file was only downloaded from endpoints where it was executed.

Questions to answer:

- How many endpoints downloaded the attachment?
- Which endpoints downloaded it?
- Which endpoint executed it?
- Which endpoints show that the file was not executed?

Walkthrough finding:

- **Three endpoints downloaded the attachment.**
- **One endpoint executed the file.**

Use the table below to document the actual host names shown in the lab:

| Endpoint | Attachment downloaded? | File executed? | Response priority |
|---|---|---|---|
| Endpoint 1 — replace with lab host name | Yes | No — if confirmed in lab | Quarantine file; verify endpoint |
| Endpoint 2 — replace with lab host name | Yes | No — if confirmed in lab | Quarantine file; verify endpoint |
| Endpoint 3 — replace with lab host name | Yes | Yes — if confirmed in lab | Isolate and investigate |

**Important:** Replace the placeholder endpoint names with the exact names from your own lab session. The walkthrough establishes the totals but does not provide the endpoint names in the transcript.

### Exercise 3 — Malware Execution Investigation

**Objective:** Determine whether the downloaded attachment was executed and identify the affected endpoint.

Tasks:

1. Review the status of each endpoint in the lab.
2. Identify the endpoint marked as having executed the file.
3. Record the exact file name and execution status.
4. Determine whether the endpoint generated a malware detection or related alert.
5. Prioritize the endpoint with confirmed execution for deeper investigation.

Questions to answer:

- How many endpoints executed the file?
- Which endpoint executed it?
- What evidence supports the execution finding?
- Was a malware alert generated?

Walkthrough finding:

- One endpoint executed the attachment.
- The other two endpoints had downloaded the attachment but were shown as not having executed it.

**Analyst note:** A download is not the same as execution. A downloaded file indicates exposure, while execution evidence indicates that the file was launched. Do not label a host as confirmed malware-infected based only on a download event.

### Exercise 4 — Endpoint Investigation and Timeline Analysis

**Objective:** Reconstruct the suspicious activity on the endpoint where the attachment was executed.

Tasks:

1. Isolate the affected endpoint using the lab's response control.
2. Open the endpoint's process or activity timeline after isolation.
3. Review the sequence of recorded activity.
4. Identify the user-facing application or process associated with the download.
5. Look for suspicious child processes and command execution.
6. Review the recorded DNS activity.
7. Record the sequence and timestamps shown by the lab.

Walkthrough observations:

- The timeline showed `explorer.exe`.
- Chrome activity was visible around the file download.
- The downloaded file was shown with the name `place.pdf` in the walkthrough.
- Suspicious PowerShell activity was visible after the file was executed.
- A suspicious DNS query was also visible.

Evidence table:

| Evidence | Walkthrough observation | Analyst interpretation |
|---|---|---|
| User activity / process | `explorer.exe` visible | Provides endpoint activity context |
| Browser | Chrome activity visible | Consistent with a browser-based download |
| Downloaded file | `place.pdf` shown in the walkthrough | File associated with the suspected phishing attachment |
| PowerShell | Suspicious PowerShell activity | Requires command-line and parent/child process review |
| DNS | Suspicious DNS query | Requires domain, timestamp, and destination validation |

**Important investigation checks:**

- Capture the full process tree, including parent and child processes.
- Record the PowerShell command line, if available.
- Record file path, hash, creation time, and execution time, if available.
- Identify the queried domain and correlate it with DNS and network logs.
- Check for additional suspicious files, persistence mechanisms, or outbound connections.
- Preserve relevant logs and evidence before rebuilding or wiping the endpoint.

The transcript does not provide the full PowerShell command, DNS domain, file hash, or exact timestamps. These fields should be filled from the lab evidence if available; do not invent them.

### Exercise 5 — Scope and Impact Assessment

**Objective:** Establish which systems were exposed and which system showed evidence of execution.

Based on the walkthrough:

- Three endpoints downloaded the malicious attachment.
- One endpoint executed the attachment.
- Two endpoints had the file downloaded but not executed, according to the lab status.

Classify the endpoints carefully:

| Endpoint category | Meaning | Response |
|---|---|---|
| Downloaded, not executed | The file reached the endpoint, but execution was not observed in the lab | Quarantine the file and check for other activity |
| Downloaded and executed | Execution was observed; this endpoint is the primary investigation target | Isolate and perform deeper investigation |
| No evidence of download | No matching download evidence found | Continue monitoring and validate scope |

Further scope checks for a real environment:

- Search email logs for all recipients of the message.
- Search endpoint telemetry for the attachment name and hash across the organization.
- Check whether the same sender delivered other suspicious messages.
- Search for matching PowerShell activity and suspicious DNS queries on other endpoints.
- Check whether the affected user's account performed unusual sign-ins or accessed unusual resources.
- Determine whether data access, credential theft, lateral movement, or persistence is supported by evidence.

**Impact assessment:** The walkthrough supports a confirmed execution finding on one endpoint and attachment exposure on three endpoints. It does not, by itself, establish credential theft, lateral movement, data exfiltration, or compromise of additional systems.

## 7. Incident Response Actions

### Exercise 6 — Containment

**Objective:** Prevent the incident from spreading and reduce further impact.

Containment actions demonstrated or described in the walkthrough:

1. **Quarantine the attachment on endpoints where it was not executed.**
   - The lab provides a quarantine action for the hosts where the file was downloaded but not executed.
   - Verify that the file is no longer available for accidental execution.
2. **Isolate the endpoint where the file was executed.**
   - The walkthrough uses the lab's isolate-host action.
   - The interface confirms that the host is isolated.
3. **Preserve evidence.**
   - Record the endpoint timeline, alert details, file details, and relevant process/network evidence before destructive remediation.

Real-world containment actions may also include:

- Search for and remove or quarantine other copies of the email.
- Block the malicious sender or indicators where appropriate.
- Disable or restrict a compromised account if account compromise is supported by evidence.
- Revoke active sessions and tokens if account compromise is suspected or confirmed.
- Block malicious domains or IP addresses after validating that they are not shared legitimate infrastructure.
- Notify the incident response team and relevant stakeholders.

**Caution:** Do not disable accounts, block shared infrastructure, or isolate additional systems without evidence and an assessment of operational impact. Follow the organization's approval and escalation process.

### Exercise 7 — Eradication

**Objective:** Remove the malicious files and any persistence or other malicious changes.

The walkthrough demonstrates quarantine and host isolation. It does not describe a complete eradication procedure. The following are recommended real-world eradication steps and should be marked as proposed unless actually performed:

1. Remove the malicious attachment and any confirmed related payloads.
2. Run an appropriate endpoint security scan.
3. Inspect suspicious PowerShell activity and identify any resulting files or system changes.
4. Check common persistence locations, such as scheduled tasks, startup entries, services, and relevant registry locations.
5. Investigate whether credentials or tokens may have been exposed.
6. Reset credentials and revoke sessions when compromise is supported by evidence.
7. If system integrity cannot be trusted, rebuild the endpoint from a known-good image.
8. Validate that no known malicious indicators or persistence mechanisms remain.

Do not assume that quarantining the original attachment removes every payload or reverses all changes made after execution.

### Exercise 8 — Recovery

**Objective:** Return affected systems to normal operation safely.

Recommended recovery procedure:

1. Confirm that eradication is complete.
2. Restore the endpoint from a known-good backup or rebuild it if necessary.
3. Apply security updates and verify endpoint protection is healthy.
4. Restore approved user access and required business services.
5. Reconnect the endpoint to the network only after security validation and authorization.
6. Monitor the endpoint for repeated suspicious PowerShell activity, DNS queries, or related indicators.
7. Confirm with the system owner that the endpoint is operating normally.

The walkthrough demonstrates endpoint isolation but does not show a full system rebuild or recovery. Record these steps as proposed unless they are completed in a separate lab.

### Exercise 9 — Post-Incident Activity and Lessons Learned

**Objective:** Document the incident, identify the root cause where supported, and improve future response.

Review questions:

- How did the phishing email reach users?
- Why was the attachment downloaded?
- What allowed the attachment to execute?
- Did endpoint protection detect the activity?
- Was containment timely and effective?
- Were all recipients and affected endpoints identified?
- What security controls or user awareness improvements are needed?

Possible improvements:

- Strengthen email filtering and attachment analysis.
- Improve user phishing awareness training.
- Review endpoint protection policies and alert coverage.
- Ensure endpoint isolation and file quarantine procedures are documented.
- Improve centralized logging and retention.
- Test the phishing incident playbook through controlled exercises.

## 8. Incident Timeline

Create a timeline using the actual timestamps available in the lab. The transcript does not provide exact timestamps, so populate them from your session.

| Time | Event | Source | Notes |
|---|---|---|---|
| Record from lab | Phishing email received | Email view / email logs | Sender shown as Jeff Johnson |
| Record from lab | Attachment downloaded | Endpoint telemetry | Three endpoints reported |
| Record from lab | Attachment executed | Endpoint telemetry | One endpoint reported |
| Record from lab | Suspicious PowerShell activity | Process timeline | Record full command line if available |
| Record from lab | Suspicious DNS query | DNS / endpoint timeline | Record queried domain if available |
| Record from lab | Non-executed copies quarantined | EDR response action | Record affected host names |
| Record from lab | Executed endpoint isolated | EDR response action | Record isolation confirmation |

## 9. Final Incident Report

Use the following template to summarize your completed investigation.

### Incident Summary

A phishing email associated with the sender Jeff Johnson delivered a malicious attachment. The lab investigation identified three endpoints that downloaded the attachment. One endpoint showed evidence that the file was executed. The endpoint timeline showed Chrome activity, the downloaded file `place.pdf`, suspicious PowerShell activity, and a suspicious DNS query.

### Key Findings

- **Incident type:** Phishing / malware infection.
- **Threat vector:** Malicious email attachment.
- **Sender shown in lab:** Jeff Johnson.
- **Endpoints with attachment download:** 3.
- **Endpoints with execution observed:** 1.
- **Suspicious endpoint activity:** PowerShell activity and a suspicious DNS query.
- **Containment:** The two non-executed copies were quarantined; the endpoint with execution was isolated in the lab.

### Scope and Impact

The lab evidence supports attachment exposure on three endpoints and execution on one endpoint. Further investigation is required to determine whether the execution caused additional compromise, persistence, credential exposure, or data access. Do not report those outcomes as confirmed without supporting evidence.

### Response Status

| Response phase | Status in this project |
|---|---|
| Identification and analysis | Performed in the TryHackMe simulation |
| Quarantine of non-executed files | Demonstrated in the walkthrough |
| Isolation of executed endpoint | Demonstrated in the walkthrough |
| Full eradication | Recommended procedure; not established as completed by the transcript |
| Full recovery | Recommended procedure; not established as completed by the transcript |
| Lessons learned | Document after completing and reviewing the investigation |

### Conclusion

This investigation demonstrates why analysts must distinguish between attachment delivery, download, and execution. The three endpoints that downloaded the file were exposed, but the walkthrough identified execution on only one endpoint. The response therefore prioritized quarantine on the non-executed endpoints and isolation of the endpoint with observed execution.

The next steps in a real incident would be to complete the endpoint investigation, establish whether any additional malicious activity occurred, eradicate confirmed malicious changes, recover the affected endpoint safely, and document lessons learned.

## 10. Evidence Collection Checklist

Use this checklist when completing the project. Only mark an item complete when you have actually collected or verified it.

- [ ] Screenshot or record of the suspicious email.
- [ ] Sender, recipient, subject, and email timestamp.
- [ ] Email headers and authentication results, if available.
- [ ] Attachment name and file path.
- [ ] Attachment hash, if available.
- [ ] Names of all three endpoints that downloaded the attachment.
- [ ] Execution status for each endpoint.
- [ ] Name of the endpoint where execution was observed.
- [ ] Process tree and PowerShell command line, if available.
- [ ] Suspicious DNS query details, if available.
- [ ] Quarantine action and result for non-executed copies.
- [ ] Isolation action and confirmation for the executed endpoint.
- [ ] Investigation timeline.
- [ ] Scope and impact assessment.
- [ ] Eradication and recovery plan or evidence of completed actions.
- [ ] Final incident report.

## 11. Expected Outcomes

After completing the practical investigation, you should be able to:

1. Identify the phishing sender and malicious attachment as the threat vector.
2. Establish that three endpoints downloaded the attachment.
3. Establish that one endpoint executed the file, based on the lab status.
4. Review endpoint activity and identify suspicious PowerShell and DNS activity.
5. Quarantine files on endpoints where execution was not observed.
6. Isolate the endpoint where execution was observed.
7. Explain the difference between containment, eradication, and recovery.
8. Produce an evidence-based incident report.

## 12. References

- TryHackMe — Incident Response Fundamentals: https://tryhackme.com/
- NIST SP 800-61 Rev. 2 — Computer Security Incident Handling Guide: https://csrc.nist.gov/pubs/sp/800/61/r2/final
- MITRE ATT&CK — Phishing (T1566): https://attack.mitre.org/techniques/T1566/
- MITRE ATT&CK — PowerShell (T1059.001): https://attack.mitre.org/techniques/T1059/001/
- Microsoft Learn — Microsoft Defender for Endpoint: https://learn.microsoft.com/defender-endpoint/

## 13. Project Disclaimer

This project is for educational and defensive cybersecurity purposes. The practical investigation is based on a controlled TryHackMe lab. Do not test phishing payloads, malware, or response actions on systems or accounts without explicit authorization.

All findings should be supported by collected evidence. Clearly distinguish between:

- **Observed Evidence:** What the lab or logs directly show.
- **Analyst Findings:** Conclusions supported by the evidence.
- **Proposed Response:** Recommended actions that have not actually been performed.
