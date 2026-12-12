---
layout: default
title: "07 — Feature Comparison"
nav_order: 8
description: "Side-by-side reference for HA, BCDR, and migration scenario questions."
permalink: /07-feature-comparison/
mermaid: true
---

# 📊 Feature Comparison
{: .no_toc }

**Side-by-side reference for HA, BCDR, and migration scenario questions**
{: .fs-5 .fw-300 }

[← Back to Home](/az-305-bcdr/){: .back-to-home }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## HA vs DR — The Foundational Distinction

```mermaid
flowchart LR
    subgraph HA["High Availability"]
        direction TB
        AZ["Availability Zones\n(zone failure)"]
        AS["Availability Sets\n(rack failure)"]
        LB["Load Balancer\n(instance failure)"]
        FD["Front Door / TM\n(region latency/failure)"]
    end
    subgraph DR["Disaster Recovery"]
        direction TB
        ASR["Azure Site Recovery\n(regional outage — running workloads)"]
        BAK["Azure Backup\n(data loss / corruption / deletion)"]
        GEO["Geo-Replication\n(DB data in secondary region)"]
    end
    FAIL["Failure Event"] --> SEV{"Severity"}
    SEV -->|Single instance / zone fails| HA
    SEV -->|Full region / data corruption| DR
```

Diagram: a failure event calls for high availability when a single instance or zone fails, and for disaster recovery when a whole region fails or data is corrupted.
{: .diagram-caption}

| Dimension | HA | DR |
|-----------|----|----|
| **Trigger** | Hardware fault, zone outage | Full regional outage, ransomware, deletion |
| **Data examples** | Zone-redundant SQL, ZRS storage, Cosmos DB with AZs | Failover groups, GRS/GZRS storage, Cosmos DB multi-region, backups |
| **RTO** | Seconds (auto-failover) | Minutes to hours |
| **RPO** | Near-zero (sync replication) | Seconds to hours |
| **Cost** | Higher (always-on replicas) | Lower (standby / storage) |
| **Manual intervention** | ❌ None | Usually ✅ (trigger failover) |
| **Services** | AZs, Load Balancer, VMSS, SQL AG | ASR, Backup, Geo-replication, Traffic Manager |

---

## Backup vs ASR
{: #backup-vs-asr }

| Decision Factor | Azure Backup | Azure Site Recovery |
|----------------|-------------|---------------------|
| **Primary purpose** | Point-in-time data recovery | Continuous replication for DR failover |
| **Protects against** | Accidental deletion, corruption, ransomware | Regional outage, site failure |
| **RTO** | Hours (restore from vault) | Minutes (replicated VMs pre-staged) |
| **RPO** | Hours (last backup) | Seconds (continuous replication) |
| **Running during DR?** | ❌ (restore to new resource) | ✅ (failed-over VMs are live) |
| **Replication frequency** | Scheduled (daily/hourly/weekly) | Continuous |
| **Data stored** | Recovery Services or Backup Vault | Replica managed disks in the target region (vault holds metadata only) |
| **Soft delete / immutability** | ✅ | ❌ |
| **Cross-region** | ✅ (GRS vault + on-demand CRR) | ✅ (built-in to ASR; zone-to-zone also supported) |
| **On-premises support** | ✅ (MARS, MABS) | ✅ (VMware, Hyper-V, Physical) |
| **Cost** | Lower (backup storage) | Higher (compute pre-staged + storage) |

> ⚠️ **Key Rule:** If the scenario says "recover deleted files" or "restore to a point in time" → **Backup**. If it says "keep running in a secondary region during an outage" → **ASR**.

---

## Recovery Objectives Spectrum

| Service / Config | Typical RPO | Typical RTO | Notes |
|-----------------|------------|------------|-------|
| Zone-redundant Azure SQL Database | 0 (committed data) | < 30 seconds | Synchronous in-region HA — protects against zone loss, not region loss |
| SQL Active Geo-Replication | ≥ 0 (async, typically seconds) | < 60 seconds | Async replication, manual failover, up to 4 secondaries |
| SQL Failover Group | ≥ 0 (async, typically seconds) | < 60 seconds | Listener endpoint survives failover |
| Azure Site Recovery (Azure-to-Azure VM) | Seconds (crash-consistent points every 5 min) | Minutes | Replicated disks pre-staged |
| ASR (VMware / physical to Azure) | Near-continuous | < 2 hours | Replication appliance + Mobility Service |
| Azure Backup (VM, Standard policy) | Up to 24 hours | Hours | Restore from vault or instant-restore snapshot |
| Azure Backup (VM, Enhanced policy) | As low as 4 hours | Hours | Several backups per day |
| Azure SQL Database PITR | Minutes (log backups) | Minutes–hours | Built-in, 1–35 days |
| Azure Backup (SQL, log backup 15 min) | 15 minutes | Hours | Transaction log backup |
| Azure Backup (Blob, operational) | Seconds (point-in-time) | Minutes | Continuous protection |
| Cross-Region Restore (on demand) | ~12 hours behind primary (worst case ~36 h for VMs) | Hours | You trigger it; not automatic |

---

## Load Balancing Selection

| Scenario | Answer |
|----------|--------|
| Distribute HTTP traffic across VMs in one region | **Application Gateway** (L7) |
| Distribute TCP/UDP traffic across VMs in one region | **Azure Load Balancer** (L4) |
| Global HTTP routing + WAF + CDN | **Azure Front Door** |
| Global routing for non-HTTP (TCP, RDP, SMTP) | **Traffic Manager** (DNS-based) |
| Route based on user's country | **Traffic Manager** — Geographic |
| Active/passive DR failover | **Traffic Manager** — Priority |
| Weighted A/B traffic split | **Traffic Manager** — Weighted |
| Internal load balancing inside a VNet | **Internal Load Balancer** |
| SSL offload + URL-based routing + WAF | **Application Gateway** |

---

## Migration Tool Selection Matrix

| Source | Target | Recommended Tool | Migration Type |
|--------|--------|-----------------|----------------|
| VMware VM | Azure VM | Azure Migrate: Migration and modernization (agentless) | Rehost |
| VMware VM | AVS | HCX (vMotion / Bulk / RAV) | Rehost |
| Hyper-V / KVM VM | AVS | HCX OSAM | Rehost |
| Hyper-V VM | Azure VM | Azure Migrate: Migration and modernization | Rehost |
| Physical server / AWS / GCP | Azure VM | Azure Migrate (replication appliance + Mobility service) | Rehost |
| SQL Server | Azure SQL MI | Managed Instance link (online) / LRS / DMS | Replatform |
| SQL Server | Azure SQL DB | DMS (offline) | Replatform |
| SQL Server | SQL on Azure VM | Azure Migrate, backup/restore or DMS | Rehost |
| Oracle | Azure SQL | SSMA for Oracle | Replatform |
| Oracle | Azure PostgreSQL | Ora2Pg | Replatform |
| PostgreSQL | Azure DB for PostgreSQL | PostgreSQL migration service | Replatform |
| MySQL | Azure DB for MySQL | DMS | Replatform |
| IIS / Java web app | Azure App Service / AKS | Azure Migrate web app migration | Replatform |
| SMB / NFS file shares, NAS | Azure Files / Blob | Azure Storage Mover (or Azure File Sync for hybrid) | Rehost |
| Large dataset, limited bandwidth | Azure Storage | Azure Data Box (offline) | Rehost |
| Small dataset (< 1 TB), scripted | Azure Blob / Files | AzCopy | Rehost |

---

## AVS vs Standard VM Migration

| Factor | AVS | Azure VM (Rehost) |
|--------|-----|-------------------|
| VMware tool dependency | ✅ Preserved | ❌ Lost |
| vSphere HA / DRS | ✅ | ❌ |
| VM format change | ❌ (VMDK unchanged) | ✅ (converted to Managed Disk) |
| Migration downtime | Zero (HCX vMotion) | Brief (cutover) |
| Post-migration management | vCenter unchanged | Azure Portal |
| Monthly cost | Higher (bare metal) | Lower (VM pricing) |
| Path to modernisation | Gradual (modernise later) | Immediate |

---

## SLA Comparison

| Service / Configuration | SLA |
|------------------------|-----|
| Single VM (Premium SSD) | 99.9% |
| Two VMs in Availability Set | 99.95% |
| Two VMs across Availability Zones | 99.99% |
| App Service (Standard–Premium) | 99.95% |
| App Service Environment v3 | 99.99% |
| Azure SQL Database (locally redundant) | 99.99% |
| Azure SQL Database (zone-redundant) | Higher than locally redundant (see current SLA) |
| AKS Standard / Premium tier, no AZs | 99.9% |
| AKS Standard / Premium tier, with AZs | 99.95% |
| Cosmos DB (single region / multi-region writes) | 99.99% / 99.999% |
| AVS Private Cloud (standard) | 99.9% |
| AVS + vSAN Stretched Clusters (dual-site mirroring) | 99.99% |
| Azure Backup (vault) | 99.9% |
| Azure Site Recovery | 99.9% |
| Traffic Manager | 99.99% |
| Azure Front Door | 99.99% |

---

## Vault Type Quick-Reference

| Workload | Vault Type |
|----------|-----------|
| Azure VMs | Recovery Services Vault |
| SQL Server in VM | Recovery Services Vault |
| SAP HANA in VM | Recovery Services Vault |
| Azure Files (snapshot and vaulted) | Recovery Services Vault |
| On-premises (MARS / MABS) | Recovery Services Vault |
| Azure Blob Storage / ADLS | **Backup Vault** |
| Azure Managed Disks | **Backup Vault** |
| AKS workloads | **Backup Vault** |
| Azure Database for PostgreSQL / MySQL (Flexible Server) | **Backup Vault** |
| Azure SQL Database / SQL MI | Neither — built-in automated backups (PITR + LTR) |
| Azure Cosmos DB | Neither — built-in periodic or continuous backup |
