# Project 1 --- Phishing Attack Investigation & Incident Response

## 1. Introduction

This project investigates a phishing email that delivered a malicious
attachment to multiple endpoints. The goal is to identify affected
devices, determine whether the attachment was executed, and outline
appropriate incident response actions.

## 2. Objectives

-   Identify the phishing email and its threat vector.
-   Determine which devices downloaded and executed the attachment.
-   Investigate suspicious endpoint activity.
-   Assess the incident scope and recommend response actions.

## 3. Lab Environment

-   Platform: TryHackMe --- Incident Response Fundamentals
-   Environment: Simulated enterprise network with multiple endpoints
    and cloud EDR
-   Evidence source: Email details, endpoint status, and process
    timeline

## 4. Investigation

### Step 1 --- Phishing Email

-   Identified the suspicious sender: **Jeff Johnson**
-   Threat vector: **Email attachment**
-   Downloaded the attachment in the provided lab environment.

### Step 2 --- Attachment and Host Analysis

-   **3 devices** downloaded the attachment.
-   **1 device** executed the file.
-   The other **2 devices** had downloaded the file but had not executed
    it.

### Step 3 --- Endpoint Investigation

The process timeline on the executed host showed: - `explorer.exe` -
Chrome activity associated with downloading the file - Malicious
PowerShell execution - A suspicious DNS query

These events indicate that the attachment was executed and triggered
suspicious endpoint activity.

## 5. Incident Response

### Containment

-   Quarantine the attachment on devices where it was downloaded but not
    executed.
-   Isolate the endpoint where execution occurred to prevent further
    communication or spread.

### Eradication

-   Remove the malicious file and investigate for persistence or other
    malicious changes.
-   Run an endpoint security scan before returning the device to
    service.

### Recovery

-   Restore the affected endpoint from a known-good state if required.
-   Reconnect it only after confirming it is clean and secure.
-   Continue monitoring for related suspicious activity.

*Note: The lab demonstrated file quarantine and host isolation.
Eradication and recovery above are recommended response steps, not
actions confirmed as completed in the transcript.*

## 6. Findings

  Finding                            Result
  ---------------------------------- ------------------------------------
  Phishing sender                    Jeff Johnson
  Threat vector                      Email attachment
  Devices that downloaded the file   3
  Devices that executed the file     1
  Observed suspicious activity       PowerShell execution and DNS query

## 7. Conclusion

The investigation identified three endpoints that downloaded the
malicious attachment, with execution confirmed on one endpoint. The
appropriate response is to quarantine the unexecuted copies, isolate the
executed host, investigate and remove malicious activity, and safely
recover the affected system.

**Lab reference:** TryHackMe --- Incident Response Fundamentals
