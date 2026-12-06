# DetectionOps: Detection-as-Code Platform
[← Back to Portfolio Home](../) | [View Source Code on GitHub](https://github.com/ammielpeters/DetectionOps)

## Problem Statement
Security operations teams frequently deploy untested SIEM rules that either generate high alert fatigue or silently fail to detect real attacker techniques across heterogeneous SIEM platforms.

## Architecture & Pipeline
```text
[Sigma YAML Rules] ──▶ [Schema & Metadata Validator] ──▶ [Rule Quality Scorer]
                                                                │
[Sysmon Event ID 1] ──▶ [Telemetry Parser] ──▶ [CI Test Runner (Positive/Benign Fixtures)]
                                                                │
                                          ┌─────────────────────┼─────────────────────┐
                                          ▼                     ▼                     ▼
                                   [Splunk SPL]        [Sentinel KQL]        [Elastic Query]
