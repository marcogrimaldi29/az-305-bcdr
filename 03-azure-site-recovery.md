---
layout: default
title: "03 — Azure Site Recovery"
nav_order: 4
description: "Deep dive into Azure Site Recovery — replication scenarios, key components, RPO and RTO, recovery plans, failover types, replication policy, and exam caveats."
permalink: /03-azure-site-recovery/
mermaid: true
---

# 🔄 Azure Site Recovery
{: .no_toc }

**Disaster recovery as a service — replicate, failover, and failback Azure and on-premises workloads**
{: .fs-5 .fw-300 }

[← Back to Home](/az-305-bcdr/){: .back-to-home }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Product Overview

Azure Site Recovery (ASR) is a **Disaster Recovery as a Service (DRaaS)** solution that continuously replicates workloads from a source location to a target location. In the event of an outage, you can **fail over** to the target and keep applications running, then **fail back** when the source is restored.

ASR is the correct answer when the scenario requires **running workloads to continue in a secondary location during a regional outage** — whereas Azure Backup is for point-in-time recovery of data.

```mermaid
flowchart LR
    subgraph Source["Source (Primary)"]
        VMs["VMs / Physical Servers"]
        VMW["VMware vSphere"]
        HV["Hyper-V"]
    end
    subgraph ASR["Azure Site Recovery"]
        APPL["ASR Replication Appliance\n(on-prem VMware/Physical — modernized)"]
        PROC["Process Server role\n(cache + compress + send)"]
        MOB["Mobility Service\n(agent on each source VM)"]
    end
    subgraph Target["Target (Azure — Secondary Region)"]
        RVLT["Recovery Services Vault"]
        RVM["Replicated VMs\n(powered off until failover)"]
        RECPLAN["Recovery Plan\n(ordered failover steps)"]
    end
    Source --> ASR --> Target
    RECPLAN -->|Test / Planned / Unplanned Failover| RVM
```

Diagram: Site Recovery replicates VMs, physical servers, VMware and Hyper-V through the replication appliance to a vault in the secondary region, where a recovery plan fails over the replicated VMs.
{: .diagram-caption}

---

## Supported Scenarios
{: #supported-scenarios }

| Scenario | Source | Target | Notes |
|----------|--------|--------|-------|
| **Azure to Azure (region to region)** | Azure VMs (any region) | Different Azure region | Most common — intra-cloud DR |
| **Azure zone to zone** | Azure VMs in one Availability Zone | Another zone in the **same region** | For regions where cross-region DR is undesirable (e.g. data residency); doesn't protect against a full regional outage |
| **VMware to Azure** | On-prem VMware vSphere | Azure | **ASR replication appliance (modernized)** + Mobility Service |
| **Physical to Azure** | On-prem Windows/Linux servers | Azure | Same stack as VMware (replication appliance + Mobility Service) |
| **Hyper-V to Azure** | On-prem Hyper-V (with VMM or standalone) | Azure | Uses Azure Site Recovery Provider + agent |
| **Hyper-V to Hyper-V** | On-prem Hyper-V | Secondary on-prem site | Requires VMM |

> ⚠️ **Exam Caveat — Azure-to-Azure ASR:** For Azure VMs, the Mobility Service extension is installed automatically, so you don't configure an agent by hand. The Recovery Services vault can be in **any region except the source region**, and it's usually in the **target** region. That way, an outage in the source region doesn't take out the vault you need for failover. The one exception is **zone-to-zone** DR, where the vault is in the same region. The vault holds **metadata only**; the replicated data is in managed disks in the target region.

> ⚠️ **Exam Caveat — Classic VMware/Physical Architecture Retired:** The **classic** VMware/physical-to-Azure stack (**Configuration Server**, separate Process Server and Master Target Server) was **retired in March 2026**. New and existing protections use the **modernized** experience with the **ASR replication appliance**. If an exam answer mentions a "Configuration Server", treat it as legacy.

---

## Key Components

### Azure-to-Azure (no on-premises infrastructure needed)

| Component | Role |
|-----------|------|
| **Recovery Services Vault** | Stores replication metadata and recovery points |
| **Mobility Service** | Auto-installed extension on source Azure VMs; captures disk writes |
| **Cache Storage Account** | Temporary staging in the source region before transfer to target |
| **Replica Managed Disks** | Target disks kept in sync — powered off until failover |

### VMware/Physical to Azure (modernized — on-premises components required)

| Component | Role |
|-----------|------|
| **ASR replication appliance** | On-premises appliance (deployed from an OVA or a script). Discovers machines, orchestrates replication, and hosts the **process server** role. You can add appliances to scale out and for high availability |
| **Process server (on the appliance)** | Receives data from the Mobility Service, then caches, compresses and encrypts it and sends it to Azure |
| **Mobility Service** | Agent installed on every source VM or physical server being replicated |
| **Failback** | Uses an on-premises replication appliance to receive data from Azure during re-protect / failback |

### Hyper-V to Azure

| Component | Role |
|-----------|------|
| **Azure Site Recovery Provider** | Installed on each Hyper-V host (or on the VMM server); orchestrates replication |
| **Recovery Services agent** | Installed on each Hyper-V host; replicates data to Azure |
| **No agent inside the VMs** | Hyper-V replication works at the host level |

---

## RPO and RTO

| Workload | Typical RPO | Typical RTO |
|----------|------------|------------|
| Azure VM (Azure-to-Azure) | **Seconds** (crash-consistent) / ~60 min (app-consistent) | **Minutes** (pre-replicated disks) |
| VMware / physical to Azure | Near-continuous replication; crash-consistent points every 5 min | Minutes to ~2 hours |
| Hyper-V to Azure | Replication frequency 30 seconds / 5 minutes | Minutes to ~2 hours |

### Recovery Point Types

| Type | Description | Frequency |
|------|-------------|-----------|
| **Crash-consistent** | Captures disk state at a point in time — like pulling the power cord | Every **5 minutes** (fixed) |
| **App-consistent** | Uses VSS/pre/post scripts to quiesce the application before snapshot | **Off by default**; when enabled, at least every **1 hour** |

> ⚠️ **Exam Caveat — App-Consistent vs Crash-Consistent:** For databases (SQL Server, Oracle), **app-consistent snapshots** are required to guarantee a clean recovery without transaction log replay errors. Crash-consistent snapshots may leave databases in an inconsistent state requiring manual recovery.

---

## Recovery Plans

A **Recovery Plan** defines the **order and actions** for failing over a multi-tier application:

| Feature | Detail |
|---------|--------|
| **Groups** | Machines organised into groups; groups fail over sequentially |
| **Boot order** | Group 1 boots first (e.g., domain controllers), Group 2 next (e.g., app servers), Group 3 last (e.g., web front-ends) |
| **Azure Automation runbooks** | Custom scripts injected between groups — e.g., update DNS, reconfigure load balancer |
| **Manual actions** | Pause the plan for human intervention steps |
| **Max machines per plan** | 100 protected instances |

> ⚠️ **Exam Caveat — Recovery Plans for Multi-Tier Apps:** If the scenario involves a multi-tier application (domain controller → app server → web tier) that must fail over in a specific sequence, the answer is a **Recovery Plan** with ordered groups and optional runbook automation — not individual VM failovers.

---

## Failover Types

| Failover Type | Description | Disruption | Use Case |
|--------------|-------------|------------|---------|
| **Test Failover** | Spins up replicated VMs in an **isolated network** — source keeps running | ❌ None | DR drills, compliance testing |
| **Planned Failover** | Graceful failover — source VMs are shut down first to achieve **zero data loss** | Source stops | Planned maintenance migrations |
| **Unplanned (Emergency) Failover** | Immediate failover — source may still be running | Potential data loss | Real disaster — region outage |

> ⚠️ **Exam Caveat — Test Failover Does Not Affect Production:** Test failovers use an **isolated Azure VNet** — production VMs keep replicating and running. Always use Test Failover for DR drills to avoid accidentally taking over from a healthy source. The exam may ask which failover type is appropriate for "testing DR without impacting users" — the answer is always **Test Failover**.

---

## Replication Policy

Defaults for the Azure-to-Azure replication policy:

| Setting | Default | Notes |
|---------|---------|-------|
| **Recovery point retention** | **1 day** | Configurable up to **15 days** |
| **Crash-consistent recovery points** | Every 5 minutes | Not configurable |
| **App-consistent snapshot frequency** | **Off** | When on, the minimum interval is 1 hour |
| **Multi-VM consistency** | Off by default | Turn it on for multi-tier or clustered workloads so they share recovery points (up to 16 VMs per replication group; performance impact) |

---

## Networking Considerations

| Requirement | Solution |
|-------------|----------|
| Preserve source IP addresses in target region | Configure static IP in target NIC settings |
| Place failed-over VMs in a specific VNet/subnet | Configure target network mapping in ASR |
| Custom DNS after failover | Inject DNS update via Recovery Plan runbook |
| NSGs on target VMs | Pre-create and map in replication settings |

---

## Security

| Feature | Detail |
|---------|--------|
| **Encryption in transit** | TLS 1.2 for all replication traffic |
| **Encryption at rest** | Target disks encrypted with SSE (PMK or CMK) |
| **RBAC** | Site Recovery Contributor, Site Recovery Operator, Site Recovery Reader |
| **Managed Identity** | ASR uses managed identity to access storage and compute in target region |

---

## Common Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Keep Azure VMs running in secondary region during outage | **Azure Site Recovery** (Azure-to-Azure) |
| Replicate on-premises VMware VMs to Azure | **ASR** with the **replication appliance (modernized)** + Mobility Service |
| DR for Azure VMs without leaving the region (data residency) | **ASR zone-to-zone** disaster recovery |
| Where to create the vault for Azure-to-Azure DR | Any region **except the source** (typically the target region) |
| Test DR without affecting production | **Test Failover** (isolated VNet) |
| Fail over a 3-tier app in the correct boot order | **Recovery Plan** with ordered groups |
| Execute DNS update script during failover | **Recovery Plan + Azure Automation Runbook** |
| Require app-consistent recovery for SQL Server | Enable **app-consistent snapshots** in replication policy |
| Recover from accidental file deletion (not outage) | **Azure Backup** (not ASR — ASR is for outage DR) |
| Fail back VMware VMs from Azure to on-premises | **Re-protect + failback** through an on-premises replication appliance |
| Keep 7 days of recovery points for Azure VM DR | Increase **recovery point retention** (default 1 day, max 15 days) |
