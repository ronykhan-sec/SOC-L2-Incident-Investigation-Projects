# Project 2 --- Microsoft Entra ID & Microsoft 365 Account Compromise Investigation

## 1. Introduction

This project investigates a suspected cloud account compromise at a
fictional company using Microsoft Entra ID and Microsoft 365. The
investigation correlates authentication, identity-change, and mailbox
activity to reconstruct the incident timeline.

## 2. Objectives

-   Identify suspicious and successful sign-ins.
-   Determine the affected user, source IP, application, and login time.
-   Review identity and security-setting changes.
-   Investigate suspicious Exchange mailbox activity.
-   Build an incident timeline and recommend response actions.

## 3. Lab Environment

-   Platform: TryHackMe --- Microsoft Cloud / Entra ID investigation
    room
-   SIEM: Splunk
-   Log sources: Entra ID Sign-in Logs, Entra ID Audit Logs, and
    Microsoft 365 Unified Audit Logs

## 4. Investigation

### Step 1 --- Sign-in Investigation

Review failed and successful authentication events. Correlate the user,
timestamp, source IP, application, authentication result, MFA, and
Conditional Access details.

``` spl
index=scenario sourcetype="Azure AD:Sign-in"
```

### Step 2 --- Identity Audit Investigation

Review changes to the affected account, including password resets,
security information registration, MFA methods, role assignments, and
application permissions.

``` spl
index=scenario sourcetype="Azure AD:audit"
```

### Step 3 --- Microsoft 365 Activity

Review Exchange activity for mailbox access, inbox-rule creation, email
movement or deletion, and forwarding. If relevant, check SharePoint and
OneDrive activity for unusual file access or downloads.

``` spl
index=scenario sourcetype="O365:Management"
```

### Step 4 --- Timeline Correlation

Correlate sign-in, audit, and Microsoft 365 events using the user, time,
IP address, application, and affected resource. Distinguish confirmed
activity from suspicious activity that still needs validation.

## 5. Incident Response

-   **Containment:** Block or disable the compromised account as
    appropriate, revoke active sessions and refresh tokens, and review
    sign-in restrictions.
-   **Eradication:** Remove unauthorized MFA methods, malicious inbox
    rules, suspicious application permissions, and other persistence
    mechanisms. Reset credentials.
-   **Recovery:** Restore access only after validating the account,
    re-register trusted MFA methods, and monitor for further suspicious
    activity.

*These are recommended response actions. Record which actions were
actually performed in the lab separately from actions proposed by the
analyst.*

## 6. Key Findings from the Walkthrough

  -----------------------------------------------------------------------
  Finding                             Observed value
  ----------------------------------- -----------------------------------
  Affected account                    allan.smith@findgalore.thm

  Failed sign-in attempts             26

  Identity-related activity           Security information registration
                                      started; password reset

  Microsoft 365 workload              Exchange

  Mailbox operation                   New-InboxRule

  Email subject mentioned             Urgent approval for new internal
                                      VPN access

  Reply timestamp mentioned           2026-02-11 18:20:09

  Reply folder                        Deleted Items
  -----------------------------------------------------------------------

The exact source IP, first successful sign-in time, and other event
details should be added from the lab logs. Do not infer missing values.

## 7. Conclusion

The investigation demonstrates how a cloud account compromise can be
reconstructed by correlating Entra ID Sign-in Logs, Entra ID Audit Logs,
and Microsoft 365 audit events. Authentication records show how access
occurred, identity audit records show account changes, and Microsoft 365
records reveal activity within cloud services.

**Lab reference:** TryHackMe --- Microsoft Entra ID / Microsoft 365
cloud investigation
