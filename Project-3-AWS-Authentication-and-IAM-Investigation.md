# Project 3: AWS Authentication & IAM Investigation Using Splunk

## Introduction
This project investigates AWS authentication and identity-related activity using CloudTrail logs in Splunk. The focus is identifying who accessed an AWS environment, which credentials or identity mechanisms were used, and what API actions followed authentication.

## Objectives
- Investigate AWS Console login activity and failed authentication attempts.
- Identify suspicious authentication patterns, including login without MFA.
- Trace API activity associated with IAM users and access keys.
- Investigate role assumption (`AssumeRole`) and IAM role usage.
- Identify potentially risky IAM changes, including access-key creation and permission changes.
- Correlate identity, source IP, credential, and API activity.

## Lab Environment
- Platform: TryHackMe — Monitoring AWS Login Using Splunk
- SIEM: Splunk
- Log source: AWS CloudTrail
- Main focus: AWS IAM, Console Login, Access Keys, AssumeRole, S3 API activity, and IAM changes.

## Investigation Steps

### 1. AWS Console Login Monitoring
Reviewed `ConsoleLogin` events to identify login attempts, source IP addresses, user identities, MFA usage, and authentication outcomes.

Example query:
```spl
index=AWS eventName="ConsoleLogin"
| table _time userIdentity.arn sourceIPAddress
    additionalEventData.MFAUsed errorMessage
    responseElements.ConsoleLogin
```

The walkthrough investigated Thomas's authentication activity and identified 10 failed authentication attempts plus one `Too many failed authentication attempts` event. No successful login by Thomas was confirmed in the transcript.

### 2. Access Key Activity
Reviewed CloudTrail API events to understand programmatic access and identify actions associated with an IAM identity or access key.

Example query:
```spl
index=AWS
| search userIdentity.userName="Michael"
| table _time eventName userIdentity.accessKeyId
    requestParameters sourceIPAddress userAgent
```

The walkthrough traced activity associated with Michael and the S3 bucket `OSI passport-can`. The investigation considered object access and deletion events, including `GetObject` and `DeleteObject`. The transcript describes 26 files as exfiltrated and deleted, but the individual object-key matches should be validated against raw events before treating every download and deletion as a confirmed pair.

### 3. AWS Service Usage
Used the `eventSource` field to identify which AWS services an identity used most frequently.

Example query:
```spl
index=AWS
| stats count by eventSource
| sort -count
```

The walkthrough's answer for the most-used service by the user who did not use an access key was Amazon Bedrock.

### 4. IAM Role and AssumeRole Investigation
Reviewed `AssumeRole` events to identify the calling identity, target role, session name, source IP, and user agent.

Example query:
```spl
index=AWS eventName="AssumeRole"
| table _time userIdentity.arn
    requestParameters.roleArn
    requestParameters.roleSessionName
    sourceIPAddress userAgent
```

The investigation focused on tracing the identity that assumed a role and understanding how temporary STS credentials could be used for subsequent AWS API actions. Role session names were treated as investigation clues, not definitive proof of the actor's identity.

### 5. IAM Changes
Reviewed IAM-related CloudTrail events to identify potentially risky identity and permission changes.

Example query:
```spl
index=AWS
| search eventName="CreateAccessKey"
    OR eventName="UpdateAccessKey"
    OR eventName="AttachUserPolicy"
    OR eventName="PutUserPolicy"
    OR eventName="PutRolePolicy"
| table _time eventName userIdentity.arn
    requestParameters sourceIPAddress
```

The walkthrough examined the creation of an overprivileged access key and identified a `CreateAccessKey` event. The recorded date and time were 2025-12-29 17:59:23. The transcript describes the associated identity as the Root ARN. The exact ARN and access key ID were not clearly provided in the transcript.

## Key Findings

| Investigation area | Finding from the walkthrough |
|---|---|
| Console authentication | Thomas had 10 failed authentication attempts and one additional lockout-related event. |
| Successful login by Thomas | Not confirmed in the transcript. |
| Access key investigation | Activity associated with Michael and the S3 bucket `OSI passport-can` was examined. |
| S3 object activity | `GetObject` and `DeleteObject` events were investigated; 26 files were described as exfiltrated and deleted. |
| AWS service usage | Amazon Bedrock was identified as the most-used service for the specified user. |
| IAM changes | A `CreateAccessKey` event for an overprivileged key was investigated. |
| Access-key creation time | 2025-12-29 17:59:23. |
| Root identity | The transcript refers to a Root ARN; the exact ARN was not provided. |

## Conclusion
This investigation demonstrated how a SOC analyst can use AWS CloudTrail in Splunk to examine Console logins, failed authentication, access-key activity, S3 object operations, role assumption, and IAM changes. Correlating identity fields, source IPs, access-key IDs, event names, and request parameters helps establish which identity performed an action and what happened after authentication.

*Note: Findings are limited to details explicitly stated in the walkthrough transcript. Where exact values were not provided, they have not been inferred.*
