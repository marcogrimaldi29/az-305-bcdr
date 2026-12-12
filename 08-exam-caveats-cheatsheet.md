---
layout: default
title: "08 — Exam Caveats & Cheatsheet"
nav_order: 9
description: "Last-minute review — exam traps, decision trees, and must-memorise numbers, aligned with the AZ-305 skills measured as of April 17, 2026."
permalink: /08-exam-caveats-cheatsheet/
mermaid: true
---

# 🎯 Exam Caveats & Quick-Reference Cheatsheet
{: .no_toc }

**Last-minute review — exam traps, decision trees, and must-memorise numbers**
{: .fs-5 .fw-300 }

[← Back to Home](/az-305-bcdr/){: .back-to-home }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## ⚠️ The Most Dangerous Exam Traps

### Trap 1 — HA and DR are not the same thing
> ❌ "Deploy VMs across Availability Zones to protect against a full regional outage"
> ✅ AZs protect against **zone failure within a single region** — they do NOT protect against a complete regional outage

For full regional outage protection, combine AZs (HA) with **Azure Site Recovery** or **geo-replication** (DR). AZs alone are insufficient for regional disaster scenarios.

---

### Trap 2 — Azure Backup ≠ Azure Site Recovery
> ❌ "Use Azure Backup to keep VMs running in a secondary region during an outage"
> ✅ Azure Backup restores data **after the fact** from vault — the VM is not pre-staged and not running

Azure Backup = point-in-time recovery (hours RTO). Azure Site Recovery = pre-replicated VMs, near-instant failover (minutes RTO). If the scenario says "minimal downtime during a regional outage", the answer is **ASR**.

---

### Trap 3 — Cross-Region Restore is on demand, not automatic
> ❌ "Azure Backup automatically restores VMs to the paired region when the primary region fails"
> ✅ Cross-Region Restore must be **started by you**. You can run it at any time (including DR drills), but it never fails over automatically

Data in the secondary region can be **12+ hours** behind (worst case about 36 hours for VMs). For automated, low-RPO continuity during a regional outage, use **Azure Site Recovery**, not Backup CRR.

---

### Trap 4 — Vault redundancy cannot be changed after items are protected
> ❌ "Switch from LRS to GRS after you discover you need cross-region restore"
> ✅ Recovery Services vault redundancy is **locked once items are protected**; for a Backup vault it's fixed when the vault is created

If cross-region restore is needed, plan for **GRS** before configuring the first backup. You cannot change the setting retroactively.

---

### Trap 5 — Soft delete default is 14 days, not 180
> ❌ "Soft delete keeps deleted backup data for 180 days by default"
> ✅ The **default soft delete period is 14 days** — enhanced soft delete can be configured up to 180 days

**Enhanced soft delete** (14–180 days) and **always-on** soft delete (irreversible) must be configured explicitly. The default is 14 days.

---

### Trap 6 — Locked Immutable Vault is irreversible
> ❌ "Lock the vault as immutable and unlock it next quarter for a retention policy change"
> ✅ A **locked immutable vault cannot be unlocked** — ever. This is intentional for regulatory compliance

Only lock a vault as immutable when permanent WORM compliance is required. Test with an unlocked immutable vault first.

---

### Trap 7 — Recovery Services Vault ≠ Backup Vault
> ❌ "Store Azure Blob backups in a Recovery Services Vault"
> ✅ Azure Blob Storage, Managed Disks, and AKS workloads require a **Backup Vault** — not a Recovery Services Vault

Azure VMs, SQL Server / SAP HANA in VMs, Azure Files and on-premises workloads use a Recovery Services vault. The newer workloads (Blobs, ADLS, Disks, AKS, PostgreSQL / MySQL Flexible Server) use a Backup vault. **Azure SQL Database** uses neither: it has built-in automated backups (PITR 1–35 days, LTR up to 10 years).

---

### Trap 8 — ASR Test Failover does not affect production
> ❌ "Avoid running DR drills because Test Failover will interrupt production VMs"
> ✅ Test Failover starts VMs in an **isolated VNet** — source VMs keep running and replicating

Test Failovers are completely safe for production. The exam expects you to recommend Test Failovers for DR validation exercises.

---

### Trap 9 — ASR app-consistent snapshots are needed for databases
> ❌ "Use crash-consistent snapshots for SQL Server DR with ASR"
> ✅ Crash-consistent snapshots may leave SQL Server in an **inconsistent state** requiring manual recovery

For database workloads, configure **app-consistent snapshots** in the ASR replication policy to ensure clean recovery points.

---

### Trap 10 — AVS Gen 1 requires ExpressRoute; Gen 2 lives in your VNet
> ❌ "Connect an AVS (Gen 1) private cloud to an Azure VNet using only a VPN Gateway"
> ✅ A **Gen 1** private cloud connects to Azure VNets through its **managed ExpressRoute circuit** (included at no extra charge). A VPN can add to it but can't replace it

**AVS Gen 2** (AV64 only) deploys **directly inside an Azure VNet**, so it needs no ExpressRoute circuit to reach Azure services. Gen 2 doesn't support stretched clusters.

---

### Trap 11 — On-prem to AVS requires Global Reach
> ❌ "Use a regular VNet gateway to connect on-premises directly to AVS"
> ✅ Direct on-premises ↔ AVS connectivity requires **ExpressRoute Global Reach** (chaining two ExpressRoute circuits)

Without Global Reach, on-prem → AVS traffic must hairpin through an Azure VNet, adding latency and complexity.

---

### Trap 12 — AVS minimum is 3 hosts, SLA without stretched clusters is 99.9%
> ❌ "Deploy 2 AVS hosts for a small proof-of-concept with a 99.99% SLA requirement"
> ✅ AVS requires a **minimum of 3 hosts** (vSAN quorum). Standard SLA is **99.9%** — reach 99.99% only with vSAN stretched clusters

Stretched clusters (Gen 1 only; AV36, AV36P, AV52) need at least **6 hosts (3 per AZ)**, scale in pairs, and use a Microsoft-managed witness in a third AZ. The 99.99% SLA applies to VMs with a **dual-site mirroring** storage policy.

---

### Trap 13 — HCX vMotion is one VM at a time
> ❌ "Use HCX vMotion to migrate 500 VMs within a 2-week window"
> ✅ HCX vMotion migrates **one VM at a time** with zero downtime — for bulk migration use **HCX Bulk Migration** or **RAV**

HCX Replication Assisted vMotion (RAV) combines bulk parallel replication with zero-downtime final cutover — the best of both approaches at scale.

---

### Trap 14 — Rehost vs Replatform vs Refactor vs Rearchitect
> These four are the most often confused strategies:
> - **Rehost** = VM → Azure VM. No changes. Tool: Azure Migrate.
> - **Replatform** = app moves to a managed service with minimal changes and no code rewrite. Tools: DMS, MI link, web app migration.
> - **Refactor** = code changes, **same architecture** (for example, so the app runs on PaaS).
> - **Rearchitect** = **architecture** and code change to use cloud-native patterns (microservices, serverless).

If a scenario says "no code changes, just move to Azure", it is **Rehost** even if the destination is a managed service — unless the runtime or engine itself changes (then it's Replatform).

---

### Trap 15 — Traffic Manager vs Front Door
> ❌ "Use Traffic Manager for a global web application with WAF requirements"
> ✅ Traffic Manager is **DNS-based** — it cannot inspect or modify HTTP traffic, so it cannot provide WAF

For global web apps with WAF, DDoS, SSL offload, and caching → **Azure Front Door**. For non-HTTP global routing (TCP, RDP) or when DNS-only routing is acceptable → **Traffic Manager**.

---

### Trap 16 — DMS Premium SKU and Azure Data Studio are retired
> ❌ "Use the DMS Premium SKU / the Azure Data Studio migration extension for an online SQL Server migration"
> ✅ **DMS (classic)**, with its Standard and Premium SKUs, was retired on **March 15, 2026**. **Azure Data Studio** was retired on **February 28, 2026**

For SQL Server → **Azure SQL Managed Instance** with minimal downtime, the best answer is the **Managed Instance link** (the only true online option to Business Critical), with **LRS** or **DMS** online as alternatives. **Azure SQL Database** remains **offline-only** with DMS.

---

### Trap 17 — Azure Migrate performance-based sizing needs data
> ❌ "Run a performance-based assessment on day 1 of discovery for accurate sizing"
> ✅ Performance-based assessments need **at least 1 day** (recommended 30 days) of utilisation data

For immediate assessments (no history), use **as-on-premises sizing** and right-size post-migration.

---

### Trap 18 — Agentless dependency analysis isn't VMware-only any more
> ❌ "Hyper-V and physical servers need the Dependency Agent for dependency mapping"
> ✅ **Agentless** dependency analysis is available for **VMware, Hyper-V, physical servers and other clouds**. Agent-based (MMA + Dependency Agent) is legacy

---

### Trap 19 — ASR classic Configuration Server is retired
> ❌ "Deploy a Configuration Server to replicate on-premises VMware VMs to Azure"
> ✅ The classic architecture was **retired in March 2026**. VMware/physical-to-Azure DR uses the **ASR replication appliance (modernized)** + Mobility Service

The Azure-to-Azure vault can be in **any region except the source** (typically the target), not a mandatory "third region".

---

### Trap 20 — Operational backup lives in the same storage account
> ❌ "Blob operational backup protects us if the storage account is deleted by ransomware"
> ✅ **Operational** blob backup (and Azure Files **snapshot** backup) keeps data **in the source account**. Use **vaulted** backup for protection against loss of the account and for long-term retention

---

### Trap 21 — Not every Azure SQL tier can be zone-redundant
> ❌ "Enable zone redundancy on a Standard (DTU) Azure SQL database"
> ✅ Zone redundancy is available for **General Purpose, Business Critical, Hyperscale (vCore)** and **Premium (DTU)**, but **not Basic or Standard**

For cross-region continuity with an **unchanged connection string**, use a **failover group**. For **several readable secondaries** of one database, use **active geo-replication**.

---

### Trap 22 — SSMA doesn't migrate to PostgreSQL
> ❌ "Use SSMA to migrate an Oracle database to Azure Database for PostgreSQL"
> ✅ **SSMA** converts Oracle, Db2, MySQL, SAP ASE and Access to **SQL Server / Azure SQL**. For Oracle → PostgreSQL, use **Ora2Pg**

---

### Trap 23 — Storage Mover vs File Sync vs Data Box
> - **Azure Storage Mover**: managed migration of SMB/NFS/S3 data to Azure Files/Blob (TB–PB scale)
> - **Azure File Sync**: hybrid sync with an on-premises cache, near-zero-downtime file server migration
> - **Azure Data Box**: offline transfer when bandwidth is limited
> - **AzCopy**: scriptable copies, small datasets (< 1 TB)

---

## 📋 Must-Memorise Numbers

### SLA Table

| Configuration | SLA |
|--------------|-----|
| Single VM (Premium SSD) | **99.9%** |
| Availability Set | **99.95%** |
| Availability Zones | **99.99%** |
| AKS Standard/Premium (no AZs / with AZs) | **99.9% / 99.95%** |
| Cosmos DB multi-region writes | **99.999%** |
| AVS Private Cloud | **99.9%** |
| AVS + Stretched Clusters | **99.99%** |
| Traffic Manager | **99.99%** |
| Azure Front Door | **99.99%** |

### Backup Retention

| Setting | Value |
|---------|-------|
| Soft delete default | **14 days** |
| Enhanced soft delete max | **180 days** |
| Daily backup max retention | **9,999 days (~27 years)** |
| Blob operational backup max | **360 days** |
| Azure SQL PITR | **1–35 days** (default 7) |
| Azure SQL LTR maximum | **10 years** |
| VM instant restore snapshots | **1–5 days** (Standard) / **1–30 days** (Enhanced) |
| CRR replication to secondary | **~12 hours** (worst-case VM RPO ~36 hours) |

### ASR Recovery Objectives

| Scenario | RPO | RTO |
|----------|-----|-----|
| Azure VM (Azure-to-Azure) | Seconds (crash-consistent points every 5 min) | Minutes |
| VMware / physical to Azure | Near-continuous (crash-consistent points every 5 min) | < 2 hours |
| Hyper-V to Azure | 30 seconds / 5 minutes replication frequency | < 2 hours |

| ASR policy default | Value |
|--------------------|-------|
| Recovery point retention | **1 day** (max 15 days) |
| App-consistent snapshots | **Off** (min interval 1 hour when on) |
| Max protected instances per recovery plan | **100** |

### AVS Limits

| Property | Value |
|----------|-------|
| Minimum hosts per cluster | **3** (6 for a stretched cluster) |
| Maximum hosts per cluster | **16** |
| Maximum clusters per private cloud | **12** |
| Maximum hosts per private cloud | **96** |
| AVS SLA (standard) | **99.9%** |
| AVS SLA (stretched clusters) | **99.99%** |

### Azure Migrate Limits

| Property | Value |
|----------|-------|
| VMware VMs per appliance | **10,000** |
| Hyper-V VMs per appliance | **5,000** |
| Physical servers per appliance | **1,000** |
| Servers per project | **35,000** |
| Concurrent agentless VMware replications | **500** |

---

## ⚡ Decision Tree — BCDR and Migration

```mermaid
flowchart TD
    Start(["What do you need to protect\nor migrate?"])

    Start --> A{"Type of protection?"}
    A -->|"Data recovery\n(deletion, corruption)"| BACKUP["💾 Azure Backup"]
    A -->|"Workload continuity\n(outage, regional failure)"| B{"Intra-region\nor cross-region?"}
    B -->|"Survive zone failure\n(same region)"| HA["🏗️ Availability Zones\n+ Zone-Redundant Services"]
    B -->|"Survive regional outage\n(cross-region)"| ASR["🔄 Azure Site Recovery"]

    Start --> C{"Type of migration?"}
    C -->|"VMware — preserve VMDK\nand vSphere tools"| D{"Scale?"}
    D -->|"Individual VMs\nzero downtime"| HCXV["🌿 HCX vMotion"]
    D -->|"Bulk / many VMs"| HCXB["🌿 HCX Bulk / RAV"]
    C -->|"VMware → Azure VMs\n(refactor later)"| AM["🔭 Azure Migrate"]
    C -->|"SQL Server migration"| E{"Downtime tolerance?"}
    E -->|"Near-zero downtime → SQL MI"| MILINK["Managed Instance link\n(or LRS / DMS online)"]
    E -->|"Offline OK / Azure SQL DB"| DMSO["DMS\n(offline)"]
    C -->|"File shares / unstructured"| F{"Bandwidth?"}
    F -->|"Good"| SMOVER["Azure Storage Mover"]
    F -->|"Limited"| DBOX["Azure Data Box"]
    C -->|"IIS web apps"| APPSVC["App Service\nMigration Assistant"]
```

Diagram: decision tree for choosing the backup, disaster recovery or migration service from what you need to protect or migrate.
{: .diagram-caption}

---

## 🃏 Flash Card — One-Line Definitions

| Service | One-Line Definition |
|---------|-------------------|
| **High Availability** | Eliminates single points of failure — survives component or zone failures automatically |
| **Disaster Recovery** | Restores service after a catastrophic failure — requires separate replication/backup strategy |
| **Azure Backup** | Scheduled or continuous point-in-time protection — vaults, agents, policies, soft delete |
| **Azure Site Recovery** | Continuous replication for DR failover — pre-staged VMs, Recovery Plans, minutes RTO |
| **Azure Migrate** (now Azure Catalyst) | Unified migration hub: discovery and assessment, migration and modernization |
| **Business Continuity Center** | Single pane for Backup and ASR at scale (replaces Backup Center) |
| **Azure VMware Solution** | Managed VMware SDDC on Azure bare metal: vSphere, vSAN, NSX, HCX unchanged |
| **HCX vMotion** | Live zero-downtime migration of individual running VMs between vSphere environments |
| **Migration strategies** | Retire, Retain, Rehost, Replatform, Refactor, Rearchitect, Rebuild, Replace |
| **CAF migration process** | Plan → Prepare → Execute → Evaluate → Decommission |
| **Landing Zone** | Pre-configured Azure environment — governance, networking, security before first workload |
| **Managed Instance link** | Distributed-AG replication from SQL Server to SQL MI: the most minimal-downtime migration |
| **Azure Storage Mover** | Managed migration service for SMB/NFS/S3 data to Azure Files and Blob |

---

## 🔑 Feature Lock-In Summary

| If the exam says… | The answer is… |
|------------------|---------------|
| Survive a zone failure with zero downtime | **Availability Zones** |
| Survive a complete regional outage | **Azure Site Recovery** (+ AZs for HA within region) |
| Recover deleted backup data within 14 days | **Soft Delete** (default) |
| WORM compliance, irreversible backup protection | **Locked Immutable Vault** |
| Cross-region restore from Backup | **GRS vault** + Cross-Region Restore (on demand) |
| Azure Blob / Managed Disk backup | **Backup Vault** |
| Azure VM backup several times a day | **Enhanced** backup policy |
| Keep Azure SQL backups for years | **Long-term retention** (up to 10 years) |
| SQL DB failover with unchanged connection string | **Failover group** |
| Storage must survive zone + region failure, readable secondary | **RA-GZRS** |
| Azure VM / SQL / SAP HANA backup | **Recovery Services Vault** |
| Protect on-prem files/folders | **MARS Agent** → Recovery Services Vault |
| Protect on-prem VMware workloads (backup) | **MABS** → Recovery Services Vault |
| Replicate on-prem VMware to Azure (DR) | **ASR** + replication appliance (modernized) + Mobility Service |
| Test DR without impacting production | **ASR Test Failover** (isolated VNet) |
| Multi-tier app failover in correct order | **ASR Recovery Plan** with ordered groups |
| Migrate VMware without changing VM format | **AVS** + HCX |
| Connect AVS (Gen 1) to Azure | **ExpressRoute** (managed circuit, required) |
| AVS inside an existing VNet, no ExpressRoute | **AVS Gen 2** |
| Connect on-prem directly to AVS | **ExpressRoute Global Reach** |
| Zero-downtime live migration of a single VM | **HCX vMotion** |
| Migrate 500 VMs quickly with brief cutover | **HCX Bulk Migration** or **RAV** |
| AVS 99.99% SLA | **vSAN Stretched Clusters** |
| Global web routing with WAF | **Azure Front Door** |
| Global non-HTTP routing / active-passive DR | **Traffic Manager** |
| Online SQL Server → SQL MI migration, minimal downtime | **Managed Instance link** |
| Migrate NAS/SMB/NFS file shares to Azure | **Azure Storage Mover** |
| Migrate VMs as-is with no changes | **Rehost** via Azure Migrate |
| Move SQL Server to managed service, minimal change | **Replatform** via DMS / MI link |

---

## ✅ Final Exam Checklist

Before sitting the exam, verify you can answer these without hesitation:

- [ ] What is the difference between HA and DR — which Azure services serve each?
- [ ] What SLA does a single VM get without AZ? With Availability Set? With AZs?
- [ ] What is the difference between Recovery Services Vault and Backup Vault?
- [ ] Which workloads go in which vault type?
- [ ] What is the default soft delete period? What is the maximum?
- [ ] What happens when you lock an immutable vault?
- [ ] What vault redundancy is required for Cross-Region Restore?
- [ ] What is the difference between Test Failover, Planned Failover, and Unplanned Failover in ASR?
- [ ] When do you need app-consistent snapshots vs crash-consistent?
- [ ] What is an ASR Recovery Plan and when is it needed?
- [ ] What's the difference between active geo-replication and failover groups?
- [ ] Which Azure Storage redundancy option survives a zone **and** a region failure?
- [ ] How do you back up Azure SQL Database, Cosmos DB and Azure Files?
- [ ] What's the difference between operational and vaulted blob backup?
- [ ] What connectivity does AVS Gen 1 require, and how does Gen 2 differ?
- [ ] What is the minimum number of hosts in an AVS private cloud?
- [ ] What is the difference between HCX vMotion, Bulk Migration, and RAV?
- [ ] When does AVS achieve 99.99% SLA?
- [ ] What are the migration strategies (Rs), and which tool maps to Rehost vs Replatform?
- [ ] What are the CAF migration phases?
- [ ] Which option gives a true online migration to SQL MI Business Critical?
- [ ] When would you choose Storage Mover, File Sync, Data Box or AzCopy?
- [ ] When should you use Traffic Manager vs Azure Front Door?
- [ ] What is an Azure Landing Zone and when should it be deployed?
