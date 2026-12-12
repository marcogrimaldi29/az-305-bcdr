---
layout: default
title: "01 — High Availability Design"
nav_order: 2
description: "Deep dive into high availability design — HA vs DR, region pairs, Availability Zones, SLA composition, load balancing and global routing, HA for compute, relational data, and semi-structured/unstructured data, and exam caveats."
permalink: /01-high-availability/
mermaid: true
---

# 🏗️ High Availability Design
{: .no_toc }

**Eliminating single points of failure — regions, zones, redundancy patterns, and SLA composition**
{: .fs-5 .fw-300 }

[← Back to Home](/az-305-bcdr/){: .back-to-home }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## HA vs DR
{: #ha-vs-dr }

These two concepts are the **most commonly confused** in AZ-305 scenarios. They are complementary but fundamentally different in scope, cost, and tooling:

| Dimension | High Availability (HA) | Disaster Recovery (DR) |
|-----------|----------------------|----------------------|
| **Goal** | Prevent downtime during failures | Restore service after a catastrophic failure |
| **Scope** | Hardware faults, zone outages, rolling failures | Full regional outage, data corruption, ransomware |
| **Mechanism** | Redundancy, load balancing, auto-failover | Replication, backup restore, manual/automated failover |
| **RTO target** | Seconds to minutes (often zero) | Minutes to hours |
| **RPO target** | Near-zero (synchronous replication) | Minutes to hours (async replication or backup) |
| **Cost** | Higher baseline (always running replicas) | Lower baseline (standby / backup storage) |
| **Azure services** | AZs, Load Balancer, Traffic Manager, Front Door, Always On AG | Azure Site Recovery, Azure Backup, Geo-replication |

> ⚠️ **Exam Caveat — HA ≠ DR:** If the scenario says "survive a complete regional outage" or "recover from accidental deletion", HA alone is insufficient — **DR services (ASR, Backup)** are required. If the scenario says "survive a single VM or zone failure with zero downtime", the answer is HA (Availability Zones, Load Balancer) — not ASR.

---

## Azure Regions and Region Pairs

Azure organises its infrastructure into **regions** (physical locations with one or more datacentres). Many older regions are also part of a **region pair** (two regions within the same geography for DR purposes). Many newer regions are **nonpaired** and rely on **Availability Zones** for resilience, so you can't assume every region has a pair.

```mermaid
flowchart LR
    subgraph Geo["Geography: Europe"]
        subgraph RP["Region Pair"]
            WE["West Europe\n(Amsterdam)"]
            NE["North Europe\n(Dublin)"]
        end
        subgraph AZ_WE["West Europe — Availability Zones"]
            Z1["Zone 1"]
            Z2["Zone 2"]
            Z3["Zone 3"]
        end
    end
    WE <-->|Paired replication| NE
    WE --- AZ_WE
```

Diagram: West Europe and North Europe form a region pair with paired replication, and West Europe also has three Availability Zones.
{: .diagram-caption}

### Region Pair Properties

| Property | Detail |
|----------|--------|
| **Sequential updates** | Azure updates paired regions sequentially — one region at a time |
| **Prioritised recovery** | During a broad outage, one region per pair is prioritised for recovery |
| **Data residency** | Region pairs stay within the same geography (exception: Brazil South pairs with South Central US) |
| **Asymmetric pairs** | Some pairs are one-way (Brazil South replicates to South Central US, but not the other way) |
| **Distance** | Typically several hundred miles apart, to reduce the chance of one disaster hitting both |
| **GRS replication target** | Geo-redundant storage replicates to the paired region |
| **No automatic failover** | Pairing doesn't fail your workloads over for you; you design and trigger regional failover yourself |

> ⚠️ **Exam Caveat — GRS Paired Region:** Azure geo-redundant storage (GRS) replicates data **asynchronously** to the **paired region**, and you can't choose the secondary region. If you need a secondary of your choice, use object replication or replicate to any region yourself.

> ⚠️ **Exam Caveat — Nonpaired Regions:** Many newer regions have **no pair**. For those, design multi-region DR yourself: pick a secondary region, then use ASR, geo-replication, or object replication to it. Within a nonpaired region, resilience comes from **Availability Zones**.

---

## Availability Zones

Availability Zones (AZs) are **physically separate datacentres** within a single region, each with independent power, cooling, and networking. They are the foundation of intra-region HA.

### Zonal vs Zone-Redundant Services

| Pattern | Description | Example Services |
|---------|-------------|-----------------|
| **Zonal** | Resource pinned to a specific zone | VM in Zone 1, Managed Disk in Zone 1 |
| **Zone-redundant** | Resource is replicated or spread across multiple zones; Azure handles a zone failure | Zone-redundant storage (ZRS), Standard Load Balancer, zone-redundant Azure SQL Database, zone-redundant VMSS |
| **Non-regional (global)** | Service isn't tied to a single region, so zone or region failures don't take it down | Azure Front Door, Traffic Manager, Microsoft Entra ID |

> ⚠️ **Exam Caveat — Zonal ≠ Zone-redundant:** A **zonal** resource is pinned to one zone and **does not** survive the loss of that zone. For HA, deploy several zonal resources across zones (for example, VMs in zones 1, 2 and 3 behind a zone-redundant load balancer), or use a zone-redundant service.

> ⚠️ **Exam Caveat — Not All Regions Have AZs:** Availability Zones are not available in all Azure regions. If the scenario specifies a region without AZs, the only intra-region HA option is an **Availability Set** (99.95% SLA). Always check region AZ availability in architecture questions.

---

## SLA Composition
{: #sla-composition }

When multiple components form a chain, the **composite SLA is the product of individual SLAs** — and it is always lower than the weakest individual SLA.

### Series (all components must be up)

```
Composite SLA = SLA₁ × SLA₂ × SLA₃ …

Example: Web App (99.95%) × SQL Database (99.99%) × Storage (99.9%)
         = 0.9995 × 0.9999 × 0.999 = 99.84%
```

### Parallel (redundant — any one component keeps the service up)

```
Composite SLA = 1 − ((1 − SLA₁) × (1 − SLA₂))

Example: Two VMs in Availability Zones (each 99.9%)
         = 1 − ((1 − 0.999) × (1 − 0.999))
         = 1 − (0.001 × 0.001) = 99.9999%
```

> ⚠️ **Exam Caveat — SLA Maths:** The exam may present an N-tier architecture and ask whether a given composite SLA is achievable. Always multiply SLAs for series components. Adding redundancy in parallel **dramatically increases** the composite SLA — two 99.9% VMs in parallel achieve ~99.9999%.

---

## Load Balancing & Global Routing

Azure offers four main load-balancing services, each operating at a different layer and scope:

| Service | Layer | Scope | Protocol | Use Case |
|---------|-------|-------|----------|----------|
| **Azure Load Balancer** | L4 (TCP/UDP) | Regional | TCP / UDP | Internal and public VM load balancing, zone-redundant |
| **Application Gateway** | L7 (HTTP/S) | Regional | HTTP / HTTPS / WebSocket | Web apps, URL-based routing, WAF, SSL offload |
| **Azure Front Door** | L7 (HTTP/S) | Global | HTTP / HTTPS | Global web acceleration, WAF, failover, CDN |
| **Traffic Manager** | DNS | Global | Any (DNS-based) | Non-HTTP global routing, multi-region failover |

### Traffic Manager Routing Methods

| Method | Description | Use Case |
|--------|-------------|----------|
| **Priority** | Route to primary; failover to secondary | Active/passive DR |
| **Weighted** | Distribute traffic by weight % | A/B testing, gradual migration |
| **Performance** | Route to lowest-latency endpoint | Global users, multi-region active/active |
| **Geographic** | Route by user's geographic location | Data sovereignty, regional content |
| **Multivalue** | Return multiple healthy endpoints | DNS clients that can try multiple IPs |
| **Subnet** | Route by client IP subnet | User-segment-based routing |

> ⚠️ **Exam Caveat — Traffic Manager vs Front Door:**
> - **Traffic Manager** is DNS-based — it directs the client to an endpoint, but all subsequent traffic goes directly to that endpoint (no proxy). Suitable for non-HTTP traffic, TCP applications.
> - **Front Door** is a reverse proxy — it terminates the connection and proxies traffic. Supports WAF, DDoS, caching, SSL offload. Suitable for HTTP/HTTPS web workloads.
> - If the scenario mentions "global routing for a web application with WAF", the answer is **Front Door**. If it says "global routing for a non-HTTP application", the answer is **Traffic Manager**.

---

## HA Patterns by Service

### Virtual Machines

| Configuration | SLA | Notes |
|--------------|-----|-------|
| Single VM + Premium SSD | 99.9% | Minimal — no redundancy |
| Availability Set (2+ VMs) | 99.95% | Rack-level fault isolation |
| Availability Zones (2+ VMs) | 99.99% | Datacenter-level fault isolation |
| VMSS + AZs | 99.99% | Auto-scale + zone redundancy |

### App Service

| Configuration | SLA |
|--------------|-----|
| Basic through Premium (single region) | 99.95% |
| App Service Environment v3 | 99.99% |
| Multi-region + Traffic Manager | Composite (higher) |

### Containers (AKS)

| Configuration | SLA |
|--------------|-----|
| Free tier | No financially backed SLA |
| Standard / Premium tier, no Availability Zones | 99.9% (API server) |
| Standard / Premium tier, with Availability Zones | 99.95% (API server) |

> ⚠️ **Exam Caveat — AKS SLA covers the control plane:** The AKS uptime SLA covers the **Kubernetes API server**. Your workloads get their HA from node pools spread across Availability Zones, several replicas, and pod disruption budgets.

---

## HA for Relational Data
{: #ha-relational-data }

The study guide lists *"Recommend a high availability solution for relational data"* as a separate skill. The key distinction is between **in-region HA** (zone redundancy) and **cross-region continuity** (geo-replication or failover groups).

### Azure SQL Database: availability models

| Service tier | HA model | Zone-redundant option? |
|--------------|----------|------------------------|
| General Purpose (vCore) | Remote storage: stateless compute + premium storage | ✅ |
| Business Critical (vCore) | Local storage: Always On–style cluster with up to 3 secondaries (one readable for free) | ✅ |
| Hyperscale (vCore) | Distributed: compute replicas + page servers + log service | ✅ (set at creation) |
| Premium (DTU) | Local storage, same as Business Critical | ✅ |
| Basic / Standard (DTU) | Remote storage | ❌ |

> ⚠️ **Exam Caveat — Zone redundancy is a tier choice:** Basic and Standard (DTU) **can't** be made zone-redundant. If the scenario needs a SQL database to survive a zone failure, pick General Purpose, Business Critical or Hyperscale (vCore), or Premium (DTU), and **enable zone redundancy**. Zone redundancy gives **RPO = 0** for committed data and a higher SLA than a locally redundant database.

### Active geo-replication vs failover groups

| Feature | Active geo-replication | Failover groups |
|---------|------------------------|-----------------|
| **Scope** | Single database | Group of databases (or a whole SQL Managed Instance) |
| **Secondaries** | Up to 4 readable secondaries, in any region (same region allowed) | One secondary server / instance, in another region |
| **Azure SQL Managed Instance** | ❌ Not supported | ✅ The only geo option for MI |
| **Connection endpoint** | Changes on failover; the app must reconnect to the new primary | **Listener endpoints** (read-write and read-only) stay the same after failover |
| **Failover** | Manual (customer-initiated) | Manual, or an automatic failover policy |
| **Replication** | Asynchronous | Asynchronous |
| **Typical objectives** | RTO < 60 s, RPO ≥ 0 (async) | RTO < 60 s, RPO ≥ 0 (async) |

> ⚠️ **Exam Caveat — Failover Group = Unchanged Connection String:** If the scenario says "the application connection string must not change after a regional failover", the answer is a **failover group** (listener endpoint). If it says "several readable copies of one database in different regions", the answer is **active geo-replication**.

### Other relational options

| Service | In-region HA | Cross-region DR |
|---------|--------------|-----------------|
| **Azure SQL Managed Instance** | Built-in HA; zone redundancy on General Purpose and Business Critical | Failover groups; Managed Instance link to SQL Server |
| **SQL Server on Azure VMs** | **Always On availability groups** or **failover cluster instances (FCI)** across Availability Zones, or in an availability set | Cross-region AG replica, ASR, Azure Backup |
| **Azure Database for PostgreSQL / MySQL (Flexible Server)** | **Zone-redundant HA** (standby in another zone) or same-zone HA; synchronous replication, automatic failover | Geo-redundant backup + geo-restore, or cross-region read replicas promoted on failover |

---

## HA for Semi-Structured and Unstructured Data
{: #ha-unstructured-data }

### Azure Storage redundancy (Blob, Files, Queue, Table, ADLS Gen2)

| Option | Copies | Survives | Read access to secondary? |
|--------|--------|----------|---------------------------|
| **LRS** | 3 copies in one datacentre | Disk / rack failure | — |
| **ZRS** | 3 copies across 3 Availability Zones | **Zone** failure | — |
| **GRS** | LRS in primary + LRS in the paired (secondary) region | **Region** failure (after failover) | ❌ Only after failover |
| **GZRS** | ZRS in primary + LRS in the secondary region | Zone **and** region failure | ❌ Only after failover |
| **RA-GRS / RA-GZRS** | As GRS / GZRS | As above | ✅ Read-only endpoint at any time |

> ⚠️ **Exam Caveat — Pick the smallest option that meets the requirement:**
> - "Survive a zone outage, keep data in one region" → **ZRS**
> - "Survive a regional outage" → **GRS** (or **GZRS** to survive zones as well)
> - "Read data from the secondary region while the primary is healthy" → **RA-GRS / RA-GZRS**
> - Geo-replication is **asynchronous**, so the secondary can lag; the *Last Sync Time* property shows the RPO. Failing over is **customer-managed** (planned or unplanned) unless Microsoft starts it.

### Azure Cosmos DB (semi-structured data)

| Configuration | Benefit |
|---------------|---------|
| **Single region + Availability Zones** | Survives a zone failure with no data loss |
| **Multiple regions, single write region** | Reads served locally; on a regional outage, **service-managed failover** promotes another region (enable it) |
| **Multi-region writes** | Every region accepts writes, which gives the highest availability (99.999% for reads and writes) |
| **Consistency level** | Strong gives RPO 0 across regions but more write latency; Session / Bounded staleness / Eventual trade consistency for latency and availability |

> ⚠️ **Exam Caveat — Cosmos DB for global HA:** If the scenario needs **single-digit-millisecond reads and writes worldwide** and must survive a region outage with **no manual action**, the answer is **Cosmos DB with multi-region writes** (or several regions with service-managed failover).

---

## Common Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Survive a complete Azure regional outage | **DR strategy** — ASR or Backup + cross-region (not just AZs) |
| Survive zone failure with zero downtime | **Availability Zones** + zone-redundant services |
| Global HTTP routing with WAF and CDN | **Azure Front Door** |
| Global failover for a non-HTTP TCP app | **Traffic Manager** (Priority routing) |
| SLA maths: are two 99.9% VMs in AZs enough for 99.99% target? | Yes — parallel SLA = 1−(0.001²) = 99.9999% |
| Route EU users to EU region, US users to US | **Traffic Manager** (Geographic routing) |
| Gradually migrate 10% of traffic to new region | **Traffic Manager** (Weighted routing) |
| N-tier app composite SLA below target | Add **redundancy** (parallel components) or upgrade tiers |
| Azure SQL database must survive a zone outage with no data loss | **Zone-redundant** General Purpose / Business Critical / Hyperscale (not Basic/Standard) |
| SQL app must fail over to another region without changing its connection string | **Failover group** (listener endpoint) |
| Several readable copies of one SQL database in different regions | **Active geo-replication** (up to 4 secondaries) |
| SQL Server on VMs needs HA across zones | **Always On availability group** across Availability Zones |
| Blob data must survive zone **and** region failures, readable in the secondary | **RA-GZRS** |
| Globally distributed JSON data, writes in every region | **Cosmos DB multi-region writes** |
