---
layout: default
title: "02 — Azure Backup"
nav_order: 3
description: "Deep dive into Azure Backup and backup for compute, databases, and unstructured data — vault types, agents, policies, soft delete, immutable vault, cross-region restore, Business Continuity Center, and exam caveats."
permalink: /02-azure-backup/
mermaid: true
---

# 💾 Azure Backup
{: .no_toc }

**Centralised backup for Azure and on-premises workloads: vaults, agents, policies, and data protection for compute, databases, and unstructured data**
{: .fs-5 .fw-300 }

[← Back to Home](/az-305-bcdr/){: .back-to-home }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Product Overview

Azure Backup is a **cloud-native backup service**. It protects:

- Azure VMs
- SQL Server and SAP HANA in VMs
- Azure Files and Blobs
- Managed Disks
- AKS
- Azure Database for PostgreSQL / MySQL
- On-premises machines

Data lives in **Recovery Services vaults** or **Backup vaults**, each with its own redundancy and retention settings. You manage everything at scale from **Azure Business Continuity Center** (shown as **Resiliency** in the portal), which replaces the legacy Backup Center.

```mermaid
flowchart TD
    subgraph Sources["Protected Workloads"]
        VM["Azure VMs"]
        SQL["SQL Server / SAP HANA in VM"]
        FILES["Azure Files"]
        BLOB["Azure Blob / ADLS"]
        DISK["Azure Managed Disks"]
        AKS["AKS"]
        PG["PostgreSQL / MySQL\nFlexible Server"]
        ONPREM["On-premises\n(Windows / Linux / Hyper-V / VMware)"]
    end
    subgraph Agents["Backup Agents"]
        EXT["Azure Backup Extension\n(VM agent — no install needed)"]
        MARS["MARS Agent\n(on-prem files/folders/system state)"]
        MABS["MABS / DPM\n(on-prem workloads)"]
    end
    subgraph Vaults["Vaults"]
        RSV["Recovery Services Vault\n(VMs, SQL/HANA in VM, Files, on-prem)"]
        BV["Backup Vault\n(Blobs, Disks, AKS, PostgreSQL, MySQL)"]
    end
    subgraph BC["Business Continuity Center (Resiliency)"]
        direction LR
        MON["Monitor"]
        GOV["Govern"]
        OPT["Protect & optimise"]
    end
    Sources --> Agents --> Vaults --> BC
```

Diagram: protected workloads go through the backup agents into a Recovery Services vault or a Backup vault, which the Business Continuity Center monitors and governs.
{: .diagram-caption}

> ⚠️ **Exam Caveat — Azure SQL Database isn't backed up by Azure Backup:** Azure SQL Database and SQL Managed Instance have **built-in automated backups** (see [Database Backup](#database-backup)). Azure Backup protects **SQL Server running inside an Azure VM**.

---

## Vault Types
{: #vault-types }

This is one of the **most exam-tested distinctions** in the Backup domain:

| Feature | Recovery Services Vault | Backup Vault |
|---------|------------------------|--------------|
| **Azure VMs** | ✅ | ❌ |
| **SQL Server in VM** | ✅ | ❌ |
| **SAP HANA in VM** | ✅ | ❌ |
| **Azure Files** (snapshot and vaulted) | ✅ | ❌ |
| **On-premises (MARS/MABS/DPM)** | ✅ | ❌ |
| **Azure Blob Storage** (operational and vaulted) | ❌ | ✅ |
| **Azure Data Lake Storage** (vaulted) | ❌ | ✅ |
| **Azure Managed Disks** | ❌ | ✅ |
| **AKS** | ❌ | ✅ |
| **Azure Database for PostgreSQL** (Flexible Server) | ❌ | ✅ |
| **Azure Database for MySQL** (Flexible Server, preview) | ❌ | ✅ |
| **Cross-region restore** | ✅ (GRS vaults) | ✅ (select workloads, e.g. PostgreSQL) |
| **Soft delete** | ✅ | ✅ |
| **Immutable vault** | ✅ | ✅ |

> ⚠️ **Exam Caveat — Vault Selection:** Blob, Managed Disk, AKS and PostgreSQL backups use a **Backup vault**, not a Recovery Services vault. Azure VM, SQL Server in VM, Azure Files and on-premises backups use a **Recovery Services vault**. Choosing the wrong vault type is a frequent exam trap.

---

## Backup Agents

| Agent | Protects | Installed On | Vault |
|-------|----------|-------------|-------|
| **Azure VM Extension** | Full VM (OS + data disks) | Auto-installed on Azure VM | Recovery Services Vault |
| **MARS (Microsoft Azure Recovery Services)** | Files, folders, system state | On-premises Windows machine or Azure VM | Recovery Services Vault |
| **MABS (Microsoft Azure Backup Server)** | VMs (Hyper-V, VMware), SQL, SharePoint, Exchange | On-premises Windows Server | Recovery Services Vault |
| **DPM (Data Protection Manager)** | Same as MABS + tape | On-premises Windows Server | Recovery Services Vault |

> ⚠️ **Exam Caveat — MARS vs MABS:** MARS protects **files and folders** on individual machines. MABS protects **entire workloads** (VMs, SQL, Exchange) and acts as a secondary backup server. If the scenario mentions protecting a VMware environment on-premises, the answer is **MABS** (not MARS).

---

## Vault Storage Redundancy

Set at the vault level. This decides where backup data is stored:

| Redundancy | Description | Use Case |
|------------|-------------|----------|
| **LRS** (locally redundant) | 3 copies in one datacentre | Dev/test, non-critical, lowest cost |
| **ZRS** (zone-redundant) | 3 copies across Availability Zones in the same region | Data residency + zone resilience |
| **GRS** (geo-redundant, default) | LRS + asynchronous copy to the paired region | Regional disaster protection; required for Cross-Region Restore |

> ⚠️ **Exam Caveat — Set Redundancy Before Protecting Items:** For a Recovery Services vault, you **can't change** storage redundancy once items are protected. For a Backup vault, it's fixed when you create the vault. Plan it up front. If you need Cross-Region Restore, choose **GRS**. There's no separate "RA-GRS" vault option: enabling CRR gives you read access to the secondary copy.

---

## Backup Policies

A backup policy sets the **frequency** (how often to back up) and the **retention** (how long to keep each recovery point).

| Backup Tier | Frequency Options | Max Retention |
|------------|------------------|---------------|
| **Operational (Azure Blob)** | Continuous (point-in-time) | 360 days |
| **Instant restore snapshot (VM)** | With each VM backup | 1–5 days (Standard policy) / 1–30 days (Enhanced policy) |
| **Daily vault** | Once per day | **9,999 days (~27 years)** |
| **Weekly vault** | Once per week | 5,163 weeks |
| **Monthly vault** | Once per month | 1,188 months |
| **Yearly vault** | Once per year | 99 years |

---

## Backup for Compute
{: #compute-backup }

### Azure VM: Standard vs Enhanced policy

| Feature | Standard policy | Enhanced policy |
|---------|-----------------|-----------------|
| **Backup frequency** | Once a day | **Several per day** (every 4, 6, 8, 12 or 24 hours) |
| **Instant restore (snapshot) retention** | 1–5 days (default 2) | 1–30 days (default 7) |
| **Trusted Launch VMs** | ❌ | ✅ Required |
| **Premium SSD v2 / Ultra Disk** | ❌ | ✅ Required |
| **Switch back to Standard** | — | ❌ Not possible |

> ⚠️ **Exam Caveat — Hourly VM backups = Enhanced policy:** If the scenario needs an RPO of **a few hours** for an Azure VM, or protects **Trusted Launch** VMs or **Ultra / Premium SSD v2** disks, the answer is the **Enhanced** backup policy.

### Other compute

| Workload | Option |
|----------|--------|
| **Azure Managed Disks** | Azure Disk Backup (Backup vault): incremental snapshots, several per day, no agent |
| **AKS** | AKS Backup (Backup vault + Backup extension in the cluster): cluster state and persistent volumes, operational and vault tiers |
| **App Service** | Built-in App Service backup/restore (app content, config and linked database) |
| **Stateless VMs / VMSS** | Often redeployed from images or IaC rather than restored |

---

## Database Backup
{: #database-backup }

| Database | Native / built-in backup | Azure Backup option |
|----------|--------------------------|---------------------|
| **Azure SQL Database** | Automated full / differential / log backups. **Point-in-time restore (PITR) for 1–35 days** (default 7). **Long-term retention (LTR) up to 10 years** | — (built in) |
| **Azure SQL Managed Instance** | Same automated backups, PITR 1–35 days, LTR up to 10 years | — (built in) |
| **SQL Server in Azure VM** | — | Recovery Services vault, **log backups as often as every 15 min** |
| **SAP HANA in Azure VM** | — | Recovery Services vault (Backint-certified) |
| **Azure Database for PostgreSQL – Flexible Server** | Automated backups, 7–35 days PITR | Backup vault for **long-term retention** (up to 10 years) |
| **Azure Database for MySQL – Flexible Server** | Automated backups, 1–35 days PITR | Backup vault long-term retention (preview) |
| **Azure Cosmos DB** | **Periodic** backup (default) or **continuous** backup with PITR (7-day or 30-day tier) | — (built in) |

> ⚠️ **Exam Caveat — Geo-restore needs geo-redundant backup storage:** Azure SQL Database lets you choose **backup storage redundancy** (LRS, ZRS, GRS, GZRS). **Geo-restore** to another region only works when backups are geo-redundant. If the scenario needs backups kept **for years** (compliance), the answer is **long-term retention (LTR)**, not PITR.

> ⚠️ **Exam Caveat — Cosmos DB continuous vs periodic:** If the scenario needs a restore to **any second** in the last 7 or 30 days, or a self-service restore without opening a support ticket, the answer is **continuous backup**. Periodic backup keeps a limited number of copies at a fixed interval.

---

## Unstructured Data Backup
{: #unstructured-data-backup }

| Workload | Option | Notes |
|----------|--------|-------|
| **Azure Blob — operational backup** | Backup vault (data stays in the source storage account) | Continuous protection, point-in-time restore, up to 360 days. Protects against deletion and corruption, but **not** loss of the account |
| **Azure Blob — vaulted backup** | Backup vault (data copied into the vault) | Scheduled copies kept off-account, long retention, protects against account deletion and ransomware |
| **ADLS Gen2 — vaulted backup** | Backup vault | Off-account copy for hierarchical-namespace accounts |
| **Azure Files — snapshot backup** | Recovery Services vault | Share snapshots kept **in the storage account**; fast restore |
| **Azure Files — vaulted backup** | Recovery Services vault | Data copied to the vault; protects against loss of the storage account |
| **Storage account features** | Blob soft delete, container soft delete, **versioning**, change feed, blob **point-in-time restore**, resource locks | Free or low-cost first line of defence; combine with Azure Backup |

> ⚠️ **Exam Caveat — Operational vs Vaulted:** **Operational** backup (blobs) and **snapshot** backup (Files) keep data in the **same storage account**. That's fast, but it **doesn't** protect you if the account itself is deleted or compromised. If the scenario mentions ransomware, long-term retention, or protection against loss of the account, the answer is **vaulted backup**.

---

## Soft Delete

Soft delete protects backup data from **accidental or malicious deletion**. When a backup item is deleted, the data is kept for an extra period before it's removed for good.

| Feature | Detail |
|---------|--------|
| **Default retention** | **14 days** after deletion |
| **Enhanced soft delete** | Configurable from **14 to 180 days** |
| **Always-on** | Can be made irreversible — cannot be disabled once locked |
| **Cost** | No charge for the first 14 days; beyond that, soft-deleted data is billed |
| **Re-protect** | Soft-deleted items can be undeleted and re-protected |
| **Scope** | Per vault |

> ⚠️ **Exam Caveat — Soft Delete Default is 14 Days:** The default soft delete period is **14 days**, not the enhanced maximum. If the scenario needs a longer protection window against accidental deletion, configure **enhanced soft delete** (up to 180 days). If the question asks for protection that can't be turned off, make soft delete **always-on**.

---

## Immutable Vault

An immutable vault enforces a **Write-Once Read-Many (WORM)** policy. Backup data can't be modified or deleted before its retention period ends, even by administrators.

| Feature | Detail |
|---------|--------|
| **Purpose** | Ransomware protection, compliance (WORM) |
| **Locking** | Unlocked (can be disabled) or **Locked** (irreversible, cannot be disabled) |
| **Scope** | Per vault |
| **Interaction with soft delete** | Complementary — immutability prevents deletion, soft delete provides a recovery window |
| **Multi-user authorization (MUA)** | Adds a **Resource Guard** so critical operations (disabling soft delete, reducing retention) need approval from a second team |

> ⚠️ **Exam Caveat — Locked Immutable Vault is Irreversible:** Once a vault is locked as immutable, it **can't be unlocked**. That's deliberate, for compliance scenarios (SEC Rule 17a-4, FINRA). If the scenario mentions regulatory WORM compliance for backups, the answer is **Locked Immutable Vault**.

---

## Cross-Region Restore

Cross-Region Restore (CRR) lets you restore backed-up data in the **secondary (paired) region**. Use it to recover from a primary region outage, or to run DR drills at any time.

| Property | Detail |
|----------|--------|
| **Vault requirement** | **GRS** vault. Can be turned on for existing GRS vaults; **can't be turned off** once enabled |
| **Supported workloads** | Azure VMs, SQL Server in VM, SAP HANA in VM, MARS, PostgreSQL (Backup vault) |
| **Replication lag** | Data reaches the secondary region within about **12 hours** of the primary backup. The worst-case secondary RPO for VMs is about **36 hours** |
| **Availability after enabling** | Up to **48 hours** before protected items show up in the secondary region |
| **Cost** | Billed at RA-GRS pricing for backup storage |
| **Trigger** | On demand, at any time: there's no need to wait for Microsoft to declare an outage. It's never automatic |

> ⚠️ **Exam Caveat — CRR is a Restore, not a Failover:** Cross-Region Restore **doesn't** fail workloads over automatically. You start the restore yourself, from data that can be hours old. For automated, low-RPO regional failover of running workloads, use **Azure Site Recovery**.

---

## Azure Business Continuity Center
{: #business-continuity-center }

**Azure Business Continuity Center** (shown as **Resiliency** in the Azure portal) is the unified management experience for **Azure Backup and Azure Site Recovery**. It works across subscriptions, regions, tenants (with Azure Lighthouse) and vault types. It replaces **Backup Center**, which is still reachable as a legacy experience.

| Capability | Detail |
|------------|--------|
| **Protection estate** | Find **unprotected resources** and configure protection |
| **Monitor** | Backup and replication jobs, alerts and health across vaults |
| **Govern** | **Azure Policy** integration to enforce backup at scale; security posture (soft delete, immutability, MUA) |
| **Report** | Backup reports (via Log Analytics) for usage, cost and compliance |
| **Multi-subscription** | Single pane of glass across subscriptions and management groups |

---

## RBAC Roles for Backup

Azure Backup has **three** built-in roles:

| Role | Permissions |
|------|-------------|
| **Backup Contributor** | Create vaults and policies and manage all backup operations. **Can't** delete the vault or grant access to others |
| **Backup Operator** | Everything a contributor can do (enable backup, on-demand backup, **restore**) **except** removing backups and managing backup policies |
| **Backup Reader** | View backup management operations only, for monitoring and auditing |

> ⚠️ **Exam Caveat — Least Privilege for Restore:** A user who needs to **trigger backups and restores** but must **not** delete backup data or change policies should get **Backup Operator**. There's no separate "restore-only" built-in role, so build a custom role if you need one. Backup vaults also use the vault's **managed identity**, which needs roles on the source resource (for example, *Disk Backup Reader* on a managed disk).

---

## Common Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Back up Azure Blobs with point-in-time restore | **Backup vault** — operational backup (not Recovery Services vault) |
| Protect blobs against storage account deletion / ransomware | **Vaulted** blob backup (Backup vault) |
| Back up Azure VMs + SQL in VM from one vault | **Recovery Services Vault** |
| Back up Azure VMs every 4 hours / Trusted Launch VMs | **Enhanced** VM backup policy |
| Keep Azure SQL Database backups for 7 years | **Long-term retention (LTR)** — up to 10 years |
| Restore an Azure SQL database to another region after an outage | **Geo-restore** (needs geo-redundant backup storage) or geo-replication / failover group for low RPO |
| Restore Cosmos DB to any point in the last 30 days | **Continuous backup** (30-day tier) |
| Protect on-premises files/folders to Azure | **MARS Agent** → Recovery Services Vault |
| Protect on-premises VMware VMs to Azure | **MABS** → Recovery Services Vault |
| Prevent backup admin from deleting backup data | **Locked Immutable Vault** + **multi-user authorization** |
| Recover backup after accidental deletion, within 14 days | **Soft Delete** (default) |
| WORM compliance for backup (SEC 17a-4) | **Locked Immutable Vault** |
| Restore VM in the secondary region after a regional outage, or for a DR drill | **Cross-Region Restore** (GRS vault, on demand) |
| Enforce mandatory backup across all subscriptions | **Azure Policy**, monitored in **Business Continuity Center** |
| Change vault redundancy after items are protected | ❌ Not possible — plan before protecting items |
