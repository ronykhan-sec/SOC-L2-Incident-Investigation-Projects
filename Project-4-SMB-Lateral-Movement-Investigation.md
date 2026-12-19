# SMB Lateral Movement Investigation

## Introduction

This project documents an Active Directory lateral movement investigation focused on **SMB (Server Message Block) share access** using Windows event logs in Splunk.

The investigation follows the TryHackMe `Detecting AD Lateral Movement` room transcript. The practical challenge evidence shows access to a remote administrative share and a suspicious service installation. The available transcript does **not** establish that the activity was definitely performed with PsExec or RDP.

## Objectives

- Understand how SMB can be abused for lateral movement.
- Investigate remote Windows share access.
- Correlate share-access events with account, source host, destination host, and time.
- Distinguish SMB share access from remote command execution.
- Avoid treating a suspicious event as proof of a complete attack technique without supporting evidence.

## Lab Environment

| Item | Details |
|---|---|
| Platform | TryHackMe |
| Room | Detecting AD Lateral Movement |
| SIEM | Splunk |
| Log source | Windows event logs |
| Practical focus | SMB share access and suspicious service installation |
| Challenge index | `challenge` |

> **Note:** The room walkthrough also discusses PsExec and RDP as separate lateral-movement techniques. This project focuses on the SMB-related evidence in the practical challenge.

## Investigation Steps

### 1. Understand SMB lateral movement

SMB is a Windows network file-sharing protocol. It can be used to access remote shares, including administrative shares such as:

- `C$`
- `ADMIN$`
- `D$`
- `IPC$`

An attacker with valid credentials and sufficient permissions may access a remote administrative share. Share access can support lateral movement, but **share access alone does not prove remote command execution**.

### 2. Identify SMB share access events

The room explains these relevant Windows Security events:

| Event ID | Meaning |
|---|---|
| 5140 | A network share was accessed |
| 5145 | Detailed check of access to a network share |
| 4624 | Successful logon |
| 4648 | Logon attempted using explicit credentials |

Event 5140 and 5145 can help identify the accessed share, account, and source address. Correlate them with authentication events and endpoint process telemetry where available.

Example Splunk query from the room's investigation flow:

```spl
index=win EventCode=5140
| search ShareName="*ADMIN$*" OR ShareName="*C$*"
| table _time host Account_Name IpAddress ShareName
```

For the practical challenge, use the challenge index:

```spl
index=challenge
| search EventCode=5140 OR EventCode=5145
| table _time host EventCode Account_Name IpAddress ShareName RelativeTargetName
| sort _time
```

Field names can differ depending on the event extraction and Splunk configuration. Confirm the available fields in the actual dataset.

### 3. Correlate the challenge evidence

The transcript reports the following challenge findings:

| Investigation item | Finding |
|---|---|
| Suspicious service name | `svc update` |
| Destination host | `THM-SHR-SRV` |
| Account associated with share access | `ryan.chen` |
| Original/source host identified in the walkthrough | `THM-HR-WS` |
| Initial commands mentioned | `whoami`, `ipconfig` |

The investigation should correlate the share-access event with the account, source host, destination host, and nearby service-installation activity.

### 4. Review the suspicious service installation

A service installation on a remote server can be suspicious, particularly when it occurs near unusual administrative-share access.

The room's challenge identifies a service named `svc update` on `THM-SHR-SRV`.

A service-installation event is useful evidence, but the service name alone does not identify the tool or prove how the service was created. Review the service binary path, account, timestamp, related process events, and surrounding network-share activity if those fields are available.

Example query for Windows System service-installation events:

```spl
index=challenge EventCode=7045
| table _time host ServiceName ImagePath ServiceType StartType AccountName
| sort _time
```

> Use the field names available in the dataset. If the challenge data uses a different event code or field mapping, adjust the query after inspecting the raw event.

## Findings

The practical challenge indicates SMB-related share access associated with `ryan.chen`, involving source host `THM-HR-WS` and destination host `THM-SHR-SRV`. The investigation also identifies a suspicious service named `svc update` on the destination server.

The transcript mentions `whoami` and `ipconfig` as initial commands.

### Evidence-based assessment

- **SMB share access:** Supported by the challenge walkthrough.
- **Suspicious service installation:** Supported by the challenge walkthrough.
- **PsExec specifically:** Not confirmed by the available challenge evidence.
- **RDP lateral movement:** Not established by this SMB challenge evidence.
- **Successful remote command execution:** Do not claim unless process/service execution evidence confirms it.

SMB share access, service installation, and remote execution are related but distinct observations. They should be correlated before concluding that a specific lateral-movement tool was used.

## Conclusion

This investigation demonstrates how a SOC analyst can use Windows share-access and service-installation telemetry to investigate possible SMB-based lateral movement in an Active Directory environment.

The key lesson is to correlate the source host, destination host, account, share name, timestamps, and service details. Do not label the activity as PsExec or RDP without supporting evidence.

## Key Takeaways

- Event ID 5140 and 5145 help investigate SMB share access.
- Event ID 4624 provides successful-logon context.
- Event ID 4648 can indicate explicit-credential use.
- Event ID 7045 can reveal service installation.
- Administrative-share access does not, by itself, prove remote execution.
- A suspicious service name does not, by itself, prove PsExec was used.
