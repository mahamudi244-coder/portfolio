---
title: "Fault-Tolerant Distributed File Synchronisation System"
description: "3-node Go/gRPC storage cluster with mTLS (SPIFFE), JWT RBAC, SHA-256 atomic writes, and anti-entropy gossip sync."
image: "/assets/images/distributed-file-sync-og.png"
image_alt: "Architecture overview of the 3-node Go/gRPC storage cluster"
---

# Fault-Tolerant Distributed File Synchronisation System

**Stack:** Go, gRPC, mTLS (SPIFFE), JWT RBAC, Docker Compose

## Overview
A 3-node distributed storage cluster designed for resilient file replication, strong integrity guarantees, and zero-trust node-to-node communication.

## Architecture & Key Engineering Decisions
- **Concurrency & Replication:** Built bounded pub-sub channels and `sync.RWMutex` locking in Go to coordinate concurrent reads, writes, and state updates safely across nodes.
- **Data Integrity & Crash Recovery:** Implemented atomic file writes verified with SHA-256 checksums, paired with periodic anti-entropy gossip synchronisation so nodes converge automatically after restarts or network partitions.
- **Zero-Trust Security:** Enforced mutual TLS (mTLS) with SPIFFE peer identities for inter-node authentication and JWT-based Role-Based Access Control (RBAC) for client operations.
- **Containerised Deployment:** Orchestrated the 3-node cluster using Docker Compose for reproducible local testing and fault-injection scenarios.

## Outcomes
- Verified consistent state recovery across simulated node crashes and network splits.
- Demonstrated end-to-end authenticated replication without single points of failure.

## System Architecture
```mermaid
flowchart LR
    Client["CLI / Client (JWT + mTLS)"] -->|gRPC| N1["Node 1 (Primary)"]
    N1 <-->|Anti-Entropy Gossip| N2["Node 2 (Replica)"]
    N2 <-->|Anti-Entropy Gossip| N3["Node 3 (Replica)"]
    N1 <-->|Anti-Entropy Gossip| N3
    N1 --> Disk1[("Atomic SHA-256 Storage")]

## System Architecture
```mermaid
flowchart LR
    Client["CLI / Client (JWT + mTLS)"] -->|gRPC| N1["Node 1 (Primary)"]
    N1 <-->|Anti-Entropy Gossip| N2["Node 2 (Replica)"]
    N2 <-->|Anti-Entropy Gossip| N3["Node 3 (Replica)"]
    N1 <-->|Anti-Entropy Gossip| N3
    N1 --> Disk1[("Atomic SHA-256 Storage")]
flowchart LR
    Mininet["Mininet + Open vSwitch (OF 1.3)"] -->|Telemetry| Ryu["Ryu SDN Controller"]
    Ryu -->|Structured Logs| PG[("PostgreSQL")]
    Ryu -->|REST Webhook| SF["Salesforce Org (FeefoPlayground)"]
