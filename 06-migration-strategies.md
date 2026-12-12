---
layout: default
title: "06 — Migration Strategies"
nav_order: 7
description: "Deep dive into migration strategies — migration strategies (the Rs), the Cloud Adoption Framework, Azure Landing Zones, tool selection for servers, databases, and unstructured data, and exam scenarios."
permalink: /06-migration-strategies/
mermaid: true
---

# 🗺️ Migration Strategies
{: .no_toc }

**Migration strategies, the Cloud Adoption Framework, Landing Zones, and tool selection for servers, databases, and unstructured data**
{: .fs-5 .fw-300 }

[← Back to Home](/az-305-bcdr/){: .back-to-home }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Migration Strategies (the "Rs")
{: #the-7-rs }

Migration strategies (also called **rationalisation** or "disposition options") are the standard way to decide how each workload is treated in a migration programme. The current Cloud Adoption Framework (CAF) and Azure migration guidance list **eight** options. Older material often talks about "5 Rs", "6 Rs" or "7 Rs"; the difference is mostly whether **Refactor** and **Rearchitect** are listed separately. The AZ-305 exam tests whether you can match a scenario to the right strategy.

```mermaid
flowchart LR
    WL["Workload"]
    WL --> R1["🗑️ Retire\nDecommission — no business value"]
    WL --> R2["🔒 Retain\nStay on-prem — not ready or can't move"]
    WL --> R3["🚀 Rehost\nLift-and-shift to IaaS VM"]
    WL --> R4["🔧 Replatform\nMinimal change — managed service"]
    WL --> R5["🧹 Refactor\nImprove code, same architecture"]
    WL --> R6["🏗️ Rearchitect\nRedesign for cloud-native patterns"]
    WL --> R7["🔨 Rebuild\nRewrite from scratch"]
    WL --> R8["🛒 Replace\nSwitch to SaaS product"]
```

Diagram: the strategies a workload can follow: retire, retain, rehost, replatform, refactor, rearchitect, rebuild or replace.
{: .diagram-caption}

### Detailed Strategy Reference

| Strategy | Also Called | What changes | Azure Example | Effort |
|----------|-------------|--------------|---------------|--------|
| **Retire** | Decommission | Workload is shut down; no business value | — | None |
| **Retain** | Revisit | Nothing: stays on-premises for compliance, latency or technical reasons (manage it with **Azure Arc**) | — | None |
| **Rehost** | Lift-and-shift | Hosting location only, with no code or config changes | On-prem VM → Azure VM; VMware → AVS | Low |
| **Replatform** | Lift, adjust and shift | Hosting platform, with small changes to use a managed service | SQL Server on VM → Azure SQL MI; IIS → App Service | Low–Medium |
| **Refactor** | — | Code, keeping the same architecture and external behaviour | Remove local-disk/session-state dependencies so the app runs on App Service | Medium |
| **Rearchitect** | — | Architecture **and** code | Monolith → microservices on AKS / Functions + Cosmos DB | High |
| **Rebuild** | Rewrite | Whole solution, rebuilt cloud-native | Legacy app rewritten as a new cloud-native app | Very High |
| **Replace** | Drop-and-shop | Adopt an equivalent SaaS product instead of migrating | Custom CRM → Dynamics 365 | Medium |

> ⚠️ **Exam Caveat — Rehost vs Replatform:** These two are the most often confused.
> - **Rehost**: the VM moves to an Azure VM with the OS, app and config unchanged. Tool: Azure Migrate.
> - **Replatform**: the app moves to a managed service (App Service, SQL MI). The app code is essentially unchanged, but the runtime or database platform changes. Tools: DMS, Managed Instance link, web app migration.
> If the scenario says "no code changes, move the VM as-is", the answer is **Rehost**. If it says "move SQL Server to a managed service with minimal changes", the answer is **Replatform**.

> ⚠️ **Exam Caveat — Refactor vs Rearchitect:** **Refactor** changes the **code** but keeps the **architecture** (for example, cleaning up code so it runs on PaaS). **Rearchitect** changes the **architecture** (for example, splitting a monolith into microservices or moving to event-driven serverless). Some older study material treats "Refactor" as a synonym for Rearchitect, so read the scenario's description of what changes.

---

## Cloud Adoption Framework (CAF)
{: #cloud-adoption-framework }

The **Microsoft Cloud Adoption Framework (CAF)** is Microsoft's decision-making framework for adopting Azure. The study guide asks you to *"evaluate a migration solution that leverages the Microsoft Cloud Adoption Framework for Azure"*.

### Foundation + adoption scenarios

CAF has a shared **foundation** that every organisation needs, plus **adoption scenarios** (such as migration, modernisation, cloud-native, AI and Azure VMware Solution) that build on it:

| Foundation area | Activities |
|-----------------|-----------|
| **Strategy** | Business justification, motivations, expected outcomes |
| **Plan** | Digital estate inventory (Azure Migrate), skills readiness, prioritised adoption plan |
| **Ready** (Azure landing zone) | Deploy the **Azure landing zone**: management groups, networking, identity, policy |
| **Govern** | Azure Policy, cost management, compliance guardrails |
| **Secure** | Security posture, Zero Trust, Defender for Cloud |
| **Manage** | Operations baseline: monitoring, backup, DR, patching |

### Migration process

For each workload or wave, a migration follows five phases:

| Phase | Activities | Outcome |
|-------|-----------|---------|
| **1. Plan** | Assess the workload (Azure Migrate), map dependencies, choose a strategy (rehost, replatform…), define success criteria | Documented scope and target |
| **2. Prepare** | Landing zone, networking, identity and governance ready; target architecture designed | Azure ready to receive the workload |
| **3. Execute** | Replicate / migrate infrastructure, data and apps; **test migration**; cutover | Production traffic on Azure |
| **4. Evaluate** | Validate function, performance, security and cost against the baseline | Migration confirmed successful |
| **5. Decommission** | Retire the source environment and licences | Source shut down |

> ⚠️ **Exam Caveat — Migrate first, then modernise:** CAF guidance is to **migrate first**, usually by **rehost or replatform**, keeping the workload functionally identical. Optimise and modernise **after** it runs on Azure. If a scenario has a hard deadline (for example, a datacentre exit), the answer is usually **rehost** now and modernise later.

---

## Azure Landing Zone

An **Azure Landing Zone** is a pre-configured, governed Azure environment that provides the foundation for migrated workloads — networking, security, identity, management, and compliance baselines are all in place before the first workload arrives.

| Component | What It Provides |
|-----------|-----------------|
| **Management Groups** | Hierarchy for applying governance at scale |
| **Subscriptions** | Isolated billing and access control boundaries |
| **Azure Policy** | Enforce governance (tagging, allowed regions, SKU restrictions) |
| **Hub-and-Spoke VNet** | Centralised connectivity, shared services, ExpressRoute / VPN |
| **Azure Firewall / NVA** | Centralised egress control |
| **Log Analytics / Monitor** | Centralised observability |
| **Microsoft Defender for Cloud** | Security posture baseline |

> ⚠️ **Exam Caveat — Landing Zone Before Migration:** The exam expects you to include Landing Zone readiness as a prerequisite step before migrating workloads. If a scenario says "the team wants to start migrating immediately without any Azure preparation", the correct recommendation is to **deploy a Landing Zone first** (even a simplified one).

---

## Migration Tool Selection by Workload

| Workload | Recommended Tool(s) |
|---------|---------------------|
| **VMware VMs → Azure VMs (rehost)** | Azure Migrate: Migration and modernization (agentless) |
| **Hyper-V VMs → Azure VMs** | Azure Migrate: Migration and modernization (ASR provider on hosts) |
| **Physical / AWS / GCP servers → Azure VMs** | Azure Migrate: Migration and modernization (replication appliance + Mobility service) |
| **VMware VMs → AVS (no format change)** | HCX (vMotion, Bulk, RAV) |
| **Hyper-V / KVM VMs → AVS** | HCX OS Assisted Migration (OSAM) |
| **SQL Server estate assessment** | Azure Migrate SQL assessment / SQL Server enabled by Azure Arc |
| **SQL Server → Azure SQL MI (minimal downtime)** | **Managed Instance link** (or LRS / DMS online) |
| **SQL Server → Azure SQL Database** | DMS (offline) |
| **SQL Server → SQL Server on Azure VM** | Azure Migrate (lift and shift the VM), backup/restore, or DMS |
| **Oracle / Db2 / SAP ASE → Azure SQL** | SSMA |
| **Oracle → Azure PostgreSQL** | Ora2Pg |
| **PostgreSQL → Azure Database for PostgreSQL** | PostgreSQL migration service (online / offline) |
| **MySQL → Azure Database for MySQL** | DMS |
| **IIS / Java web apps → App Service or AKS** | Azure Migrate web app assessment + migration |
| **File shares / object data → Azure Storage** | See [Unstructured Data Migration](#unstructured-data-migration) |
| **Large-scale VMware estate (rehost)** | Azure Migrate + agentless replication |

---

## SQL Migration Decision Tree

```mermaid
flowchart TD
    SQL["SQL Server\nMigration"]
    SQL --> COMPAT{"Full SQL Server\ncompatibility needed?"}
    COMPAT -->|Full compat + OS access| SQLVM["SQL Server on Azure VM\nTool: Azure Migrate, backup/restore or DMS"]
    COMPAT -->|Near-full compat, managed| SQLMI{"SQL Agent / CLR\n/ cross-DB queries?"}
    SQLMI -->|Yes| MI["Azure SQL Managed Instance\nTool: MI link (online) / LRS / DMS"]
    SQLMI -->|No| SQLDB["Azure SQL Database\nTool: DMS (offline)"]
```

Diagram: SQL Server migration decision tree, choosing SQL Server on an Azure VM, Azure SQL Managed Instance or Azure SQL Database, with the migration tool for each.
{: .diagram-caption}

---

## Unstructured Data Migration
{: #unstructured-data-migration }

The study guide asks you to *"recommend a solution for migrating unstructured data"*: file shares, NAS data and object storage.

| Tool | Type | Best for |
|------|------|----------|
| **Azure Storage Mover** | Fully managed migration service with an on-premises agent | **TB–PB scale** migration of **SMB / NFS** shares (Windows, Linux, NAS) to **Azure Files or Blob**; **S3 → Blob**. Keeps metadata and ACLs; incremental runs keep cutover downtime short |
| **AzCopy** | Command-line tool | Scriptable, one-off copies, and **small datasets (< 1 TB)**; Blob ↔ Blob and between accounts |
| **Azure File Sync** | Sync + cloud tiering | Windows file servers → Azure Files with **near-zero downtime**; keeps an **on-premises cache** (hybrid) and multi-site sync |
| **Azure Data Box** (Disk / Box / Heavy) | **Offline** physical transfer | Large datasets with **limited or no network bandwidth**; can be followed by Storage Mover for incremental catch-up |
| **Data Box Gateway** | Virtual appliance | Continuous one-way feed of on-premises data into Azure (archive, ingestion) |
| **RoboCopy** | Windows command-line tool | Simple SMB-to-Azure Files copies |
| **Azure Data Factory** | Data integration | Pipelines that transform or copy data into Azure (doesn't keep file metadata) |

```mermaid
flowchart TD
    U["Unstructured data\nto migrate"]
    U --> NET{"Enough network\nbandwidth?"}
    NET -->|No| DB["Azure Data Box\n(offline)"]
    NET -->|Yes| HYB{"Keep an on-prem\ncache / hybrid?"}
    HYB -->|Yes| AFS["Azure File Sync"]
    HYB -->|No| SIZE{"Large / managed\nmigration?"}
    SIZE -->|"Yes (TB–PB, SMB/NFS/S3)"| SM["Azure Storage Mover"]
    SIZE -->|"No (< 1 TB, scripted)"| AZC["AzCopy"]
```

Diagram: unstructured data decision tree, choosing Azure Data Box, Azure File Sync, Azure Storage Mover or AzCopy by bandwidth, hybrid needs and size.
{: .diagram-caption}

> ⚠️ **Exam Caveat — Storage Mover vs File Sync:** **Azure Storage Mover** is a **migration** service: move the data, cut over, and retire the source. **Azure File Sync** is a **hybrid sync and tiering** service. Choose it when users must keep working against an on-premises Windows file server, or when you want a local cache after the migration.

> ⚠️ **Exam Caveat — Offline vs Online:** If the scenario says "hundreds of TB over a slow link" or "no reliable internet connectivity", the answer is **Azure Data Box** (offline transfer). Online tools would take weeks or months.

---

## Cost Optimisation During Migration

| Strategy | Tool / Feature | Saving |
|----------|---------------|--------|
| **Azure Hybrid Benefit** | Bring existing Windows Server / SQL Server licences | Up to 40–55% |
| **Reserved Instances** | 1-year or 3-year commitment for predictable workloads | Up to 60% |
| **Right-sizing** | Performance-based Azure Migrate assessment | 20–40% vs as-on-premises sizing |
| **Dev/Test pricing** | Visual Studio subscribers — discounted VM rates | Significant |
| **Spot VMs** | Non-critical batch/dev workloads | Up to 90% |
| **Azure Advisor** | Post-migration right-size recommendations | Ongoing |

---

## Common Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Move VM to Azure with zero code or config changes | **Rehost** (Azure Migrate: Migration and modernization) |
| Move SQL Server to Azure with minimal changes, managed service | **Replatform** (Azure SQL MI via MI link / DMS) |
| Clean up code so the app runs on PaaS, without changing its architecture | **Refactor** |
| Break a monolith into microservices on AKS | **Rearchitect** |
| App depends on VMware features, cannot be refactored | **Rehost to AVS** (HCX migration) |
| Custom ERP is being replaced by SAP S/4HANA Cloud | **Replace** (SaaS adoption) |
| Legacy app with no modernisation budget, keep on-prem 2 years | **Retain** |
| Deploy Azure foundation before migrating workloads | **Azure Landing Zone** (CAF Ready) |
| Validate a migrated workload against its performance and cost baseline | CAF migration **Evaluate** phase |
| Migrate 200 TB of NAS file shares (SMB/NFS) to Azure Files with ACLs preserved | **Azure Storage Mover** |
| Migrate a file server but keep an on-premises cache | **Azure File Sync** |
| Move 500 TB to Azure with limited bandwidth | **Azure Data Box** |
| Copy 200 GB of blobs between storage accounts with a script | **AzCopy** |
| Reduce cost for predictable post-migration VMs | **Reserved Instances + Azure Hybrid Benefit** |
| Assess which workloads to migrate, retire, or retain | **Azure Migrate** digital estate assessment |
