# Cloud-Based Threat Detection & Security Analytics System
[← Back to Portfolio Home](../) | [View Source Code on GitHub](https://github.com/ammielpeters/Cloud-Threat-Detection)

## Problem Statement
Misconfigured IAM permissions, unauthorized API calls, and brute-force bursts in AWS environments can escalate quickly if raw CloudTrail logs are not continuously parsed and prioritized for SOC analysts.

## Architecture & Pipeline
```text
[AWS CloudTrail JSON Logs] ──▶ [Python Ingestion & Normalization Engine]
                                                │
                       ┌────────────────────────┴────────────────────────┐
                       ▼                                                 ▼
      [MITRE ATT&CK Behavioral Rules]                   [Threat Intelligence IP Feeds]
                       └────────────────────────┬────────────────────────┘
                                                ▼
                                  [Real-Time Flask SOC Triage UI]
