# SMB Lateral Movement Investigation

## Introduction

This project documents an investigation of **SMB (Server Message Block) share access** in an Active Directory environment using Windows event logs and Splunk.

The practical is based on the TryHackMe `Detecting AD Lateral Movement` room transcript. It focuses only on the SMB-related challenge evidence: remote share access associated with an account and a suspicious service installation on the destination server.

## Objectives

- Understand how SMB share access can support lateral movement.
- Investigate remote administrative-share access.
- Identify the account, source host, destination host, and accessed share.
- Correlate SMB share-access events with service-installation evidence.
- Build conclusions only from evidence confirmed in the practical.

## Lab Environment

| Item | Details |
|---|---|
| Platform | TryHackMe |
| Room | Detecting AD Lateral Movement |
| SIEM | Splunk |
| Log source | Windows event logs |
| Practical focus | SMB share access |
| Challenge index | `challenge` |

## Investigation Steps

### 1. Understand SMB share access

SMB (Server Message Block) is a Windows network file-sharing protocol. It allows users and systems to access shared folders and files on remote computers.

Windows administrative shares may include:

- `C$`
- `ADMIN$`
- `D$`
- `IPC$`

An attacker with valid credentials and sufficient permissions may access a remote administrative share. This can be part of lateral movement, but share access alone does not prove that a remote command was executed.

### 2. Identify SMB share access events

The room discusses these Windows Security events as useful SMB investigation telemetry:

| Event ID | Meaning |
|---|---|
| 5140 | A network share was accessed |
| 5145 | Detailed check of access to a network share |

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

Field names can differ depending on event extraction and Splunk configuration. Confirm the available fields in the actual dataset.

### 3. Investigate the practical challenge evidence

The transcript reports these findings:

| Investigation item | Finding |
|---|---|
| Account associated with share access | `ryan.chen` |
| Destination host | `THM-SHR-SRV` |
| Source host | `THM-HR-WS` |
| Suspicious service name | `svc update` |
| Initial commands mentioned | `whoami`, `ipconfig` |

The investigation focuses on the SMB share-access activity associated with `ryan.chen`, then correlates it with the suspicious service installation identified on `THM-SHR-SRV`.

### 4. Review the suspicious service installation

The challenge identifies a service named `svc update` on `THM-SHR-SRV`.

A service installation on a destination server can be suspicious when it occurs around unusual share-access activity. Review the service-installation event and correlate its timestamp and host with the SMB evidence.

Example Splunk query for Windows System service-installation events:

```spl
index=challenge EventCode=7045
| table _time host ServiceName ImagePath ServiceType StartType AccountName
| sort _time
```

Use the field names available in the dataset. If the challenge uses different field mappings, inspect the raw event and adjust the query.

A service name alone does not explain exactly how the service was created. The service binary path, account, timestamp, and related event details should be reviewed where available.

## Findings

The practical challenge indicates SMB-related share access associated with `ryan.chen`, involving:

- **Source host:** `THM-HR-WS`
- **Destination host:** `THM-SHR-SRV`
- **Suspicious service:** `svc update`

The transcript also mentions `whoami` and `ipconfig` as initial commands.

### Evidence-based assessment

- **SMB share access:** Supported by the practical walkthrough.
- **Suspicious service installation:** Supported by the practical walkthrough.
- **Successful remote command execution:** Do not claim unless the available process or service evidence confirms it.
- **Exact service binary path and source IP:** Not provided in the transcript; therefore, they are not invented here.

SMB share access and service installation are separate observations. Correlate their timestamps, hosts, and account details before deciding how they are connected.

## Conclusion

This investigation demonstrates how a SOC analyst can use Windows SMB share-access telemetry and service-installation events to investigate possible lateral movement in an Active Directory environment.

The key evidence to correlate is the account, source host, destination host, share name, timestamp, and service details. Conclusions should remain limited to what the practical logs support.

## Key Takeaways

- Event ID 5140 helps identify network share access.
- Event ID 5145 provides detailed share-access information.
- Administrative-share access can be relevant to lateral movement investigations.
- Event ID 7045 can reveal a service installation.
- Share access does not, by itself, prove successful remote execution.
- Correlate multiple events before drawing a conclusion.
