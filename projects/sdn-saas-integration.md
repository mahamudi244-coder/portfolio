---
title: "Programmable SDN & Enterprise SaaS Integration"
description: "Intent-Based Networking telemetry pipeline integrating Mininet, Ryu (OpenFlow 1.3), PostgreSQL, and Salesforce workflows."
---

> *Source code available on [GitHub](https://github.com/mahamudi244-coder).*


# Programmable SDN & Enterprise SaaS Integration

**Stack:** Python, Mininet, Ryu (OpenFlow 1.3), PostgreSQL, Salesforce

## Overview
An Intent-Based Networking (IBN) telemetry pipeline bridging programmable software-defined networks with enterprise SaaS workflows to surface network events directly inside CRM operations.

## Architecture & Key Engineering Decisions
- **SDN Control Plane:** Designed and evaluated virtual network topologies in Mininet managed by a Python-based Ryu OpenFlow controller.
- **Telemetry & Persistence:** Captured real-time flow statistics and network state changes, persisting structured event logs in PostgreSQL for auditability and latency analysis.
- **Enterprise SaaS Integration:** Connected network telemetry outputs to Salesforce workflows so operational anomalies and SLA events trigger automated tracking and visibility within the CRM.

## Outcomes
- Established an end-to-end, reproducible pipeline from OpenFlow switch telemetry to enterprise SaaS records.
- Documented latency benchmarks and architectural trade-offs for bridging infrastructure-level SDN events with business-layer CRM automation.

## Telemetry Pipeline Architecture

```mermaid
flowchart LR
    Mininet["Mininet + Open vSwitch (OF 1.3)"] -->|Telemetry| Ryu["Ryu SDN Controller"]
    Ryu -->|Structured Logs| PG[("PostgreSQL")]
    Ryu -->|REST Webhook| SF["Salesforce Org (FeefoPlayground)"]
```