# Web Secure Simulator – Vulnerability Assessment Platform
[← Back to Portfolio Home](../) | [View Source Code on GitHub](https://github.com/ammielpeters/-Web-Secure-Simulator)

## Problem Statement
Manual web application reconnaissance and raw Nmap outputs require tedious normalization before security teams can prioritize high-risk OWASP Top 10 exposures.

## Architecture & Pipeline
```text
[Target Web App] ──▶ [Python + Nmap Recon Engine] ──▶ [Flask REST API Normalizer]
                                                                │
                                                ┌───────────────┴───────────────┐
                                                ▼                               ▼
                                     [CVSS Risk Scoring]          [JSON / HTML Triage Reports]
