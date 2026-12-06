# Detection, Investigation & Containment of Lateral Movement in SDN
[← Back to Portfolio Home](../) | [View Source Code on GitHub](https://github.com/ammielpeters/SDN-Lateral-Movement-Detection-and-Containment)

## Problem Statement
Traditional perimeter defenses struggle to detect stealthy, low-and-slow east-west lateral movement inside enterprise networks, and manual firewall containment often disrupts legitimate business traffic.

## Architecture & Pipeline
```text
[LANL Flow Logs + Windows Auth Logs] ──▶ [Multi-Source Graph Correlation Engine (NetworkX)]
                                                                │
                                                  (Detects Pivot in 6.87 ms)
                                                                ▼
[Mininet + Open vSwitch Topology] ◀── [Ryu SDN Controller: OpenFlow 1.3 Drop Rule (priority=100)]
