---
layout: default
title: "04 — Azure Migrate"
nav_order: 5
description: "Deep dive into Azure Migrate — discovery, assessment, and migration tools for servers, databases, and web apps."
permalink: /04-azure-migrate/
mermaid: true
---

# 🔭 Azure Migrate
{: .no_toc }

**The unified migration hub: discover, assess, and migrate servers, databases, and web apps to Azure**
{: .fs-5 .fw-300 }

[← Back to Home](/az-305-bcdr/){: .back-to-home }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Azure Migrate Hub
{: #azure-migrate-hub }

Azure Migrate is a **central migration platform** in the Azure portal. It brings together Microsoft and ISV discovery, assessment and migration tools in a single experience. It **orchestrates** the right tool for each workload type.

> ⚠️ **Exam Caveat — Azure Migrate is now Azure Catalyst:** In November 2026, Microsoft rebranded Azure Migrate as **Azure Catalyst**. The AZ-305 study guide (skills measured as of April 17, 2026) and most exam questions still say **Azure Migrate**. Treat the two names as the same service. The built-in tools are called **Discovery and assessment** and **Migration and modernization**.

```mermaid
flowchart TD
    subgraph HUB["Azure Migrate Hub"]
        DISC["Discovery and assessment\n(servers, SQL, web apps)"]
        SMIG["Migration and modernization\n(server migration)"]
        DMS["Azure Database Migration Service\n(DMS)"]
        WEB["Web app migration\n(App Service / AKS)"]
        ISV["ISV Partner Tools\n(e.g. Carbonite, Zerto)"]
    end
    subgraph OnPrem["On-Premises Sources"]
        VMW["VMware vSphere"]
        HYP["Hyper-V"]
        PHYS["Physical / Other Cloud"]
        SQLDB["SQL Server"]
        WEBAPP["IIS / Java Web Apps"]
    end
    subgraph Azure["Azure Targets"]
        AVM["Azure VMs"]
        AVS["Azure VMware Solution"]
        AZURESQL["Azure SQL / MI / SQL on VM"]
        APPSERV["Azure App Service"]
        AKS["AKS"]
    end
    OnPrem --> HUB --> Azure
```

Diagram: the Azure Migrate hub moves on-premises servers, SQL Server and web apps to Azure VMs, Azure VMware Solution, Azure SQL, App Service or AKS.
{: .diagram-caption}

---

## Azure Migrate Appliance

The **Azure Migrate appliance** is a lightweight on-premises VM or server. It does **agentless discovery and assessment**, so you don't need agents on the source machines.

| Property | Detail |
|----------|--------|
| **Deployment** | OVA template (VMware), VHD (Hyper-V), or PowerShell installer script (physical / other clouds) |
| **Discovery** | vCenter Server APIs (VMware); Hyper-V hosts; **agentless** connection over **WinRM (Windows) / SSH (Linux)** for physical, AWS and GCP servers |
| **Data collected** | Server inventory, CPU/memory/disk usage, installed software, SQL Server instances, web apps, network dependencies |
| **Communication** | Appliance → Azure Migrate project (outbound HTTPS 443 only) |
| **Max inventory per appliance** | **10,000** VMware VMs (up to 10 vCenter Servers); **5,000** Hyper-V VMs (up to 300 hosts); **1,000** physical servers |
| **Project limit** | Discover and assess up to **35,000** servers per project |
| **Continuous assessment** | Sends performance data continuously for right-sizing |

---

## Discovery and Assessment

### Assessment Types

| Assessment | Target | Sizing Basis |
|------------|--------|-------------|
| **Azure VM assessment** | Azure VMs | As on-premises or performance-based |
| **Azure VMware Solution (AVS)** | AVS nodes | Maps VMs to AVS host SKUs |
| **Azure SQL assessment** | Azure SQL Database / Managed Instance / SQL Server on Azure VM | Readiness, migration blockers, recommended deployment, SKU and cost |
| **Web app assessment** | Azure App Service / AKS / Azure Container Apps | ASP.NET (IIS) and Java (Tomcat) app readiness |
| **PostgreSQL / MySQL assessment** | Azure Database for PostgreSQL / MySQL | Readiness and sizing for open-source databases |

### Sizing Strategies

| Strategy | Description | Best For |
|----------|-------------|---------|
| **As on-premises** | Maps current CPU/RAM directly to Azure VM size | Predictable workloads, compliance-driven sizing |
| **Performance-based** | Analyses collected utilisation data and right-sizes to actual usage | Cost-optimised migration |

> ⚠️ **Exam Caveat — Performance-Based Sizing Needs Collected Data:** A performance-based assessment is only as good as the history the appliance has collected. You can run one after **a day** of data, but **about a month** is recommended to capture peaks. If the scenario says "migrate immediately", use **as on-premises** sizing and right-size after migration.

---

## Dependency Analysis

Dependency analysis maps the **network connections** between servers, so you can find hidden dependencies and group servers into migration waves without breaking communication paths.

| Mode | How It Works | Agent Required |
|------|-------------|---------------|
| **Agentless (recommended)** | The appliance collects TCP connection data from the servers, using guest credentials | ❌ No agents on source servers |
| **Agent-based (classic)** | Microsoft Monitoring Agent (MMA) + Dependency Agent on each server, viewed via Service Map | ✅ Agents on each server |

| Feature | Agentless | Agent-based |
|---------|-----------|-------------|
| Supported sources | **VMware, Hyper-V, physical servers, AWS / GCP VMs** | VMware, Hyper-V, physical (classic projects only) |
| Process and port details | ✅ | ✅ |
| Setup complexity | Low | Medium (agents + Log Analytics workspace) |
| Status | **Generally available, recommended** | Legacy: no new onboarding (depends on the retired Log Analytics agent) |

> ⚠️ **Exam Caveat:** Agentless dependency analysis is **no longer VMware-only**. It's available for VMware, Hyper-V, physical servers and other clouds, and it's the recommended option everywhere. Treat agent-based dependency analysis (MMA + Dependency Agent) as legacy.

---

## Migration and Modernization (Server Migration)

Migrates servers to Azure using replication. It uses a similar mechanism to ASR, but it's built for a **one-time migration**, not ongoing DR.

| Source | Method |
|--------|--------|
| **VMware (agentless — recommended)** | Snapshot-based replication orchestrated by the Azure Migrate appliance; up to **500 VMs** replicating at once per vCenter (with a scale-out appliance) |
| **VMware (agent-based)** | **Replication appliance** + Mobility service on each VM |
| **Hyper-V** | **Azure Site Recovery provider + Recovery Services agent** on each Hyper-V host (no appliance, no agent in the VMs) |
| **Physical / AWS / GCP / other** | **Replication appliance** + Mobility service on each machine (migrate "as physical") |

### Migration Steps

```mermaid
flowchart LR
    DISC["1. Discover\n(Appliance)"]
    ASSESS["2. Assess\n(Right-size, cost)"]
    REP["3. Replicate\n(Continuous replication starts)"]
    TEST["4. Test Migration\n(Isolated VNet — no prod impact)"]
    CUT["5. Cutover\n(Final sync, stop source, promote target)"]
    CLEAN["6. Decommission\n(Remove source VMs)"]
    DISC --> ASSESS --> REP --> TEST --> CUT --> CLEAN
```

Diagram: the six migration steps, from discover and assess through replicate, test migration and cutover to decommission.
{: .diagram-caption}

> ⚠️ **Exam Caveat — Test Migration Before Cutover:** The **Test Migration** step starts the migrated VMs in an isolated VNet while the source machines keep running. That lets you validate before the real cutover. The exam expects this best-practice step in migration plans.

---

## Database Migration

### Azure Database Migration Service (DMS)

DMS is a fully managed service for **database migrations**. You use it from the **Azure portal, PowerShell or Azure CLI**, and it supports online (continuous sync) or offline (one-time) modes depending on the target.

| Source | Target | Mode with DMS |
|--------|--------|---------------|
| SQL Server (on-prem / VM / other cloud) | Azure SQL Database | **Offline only** ⚠️ |
| SQL Server | Azure SQL Managed Instance | Online + Offline |
| SQL Server | SQL Server on Azure VM | Online + Offline |
| MySQL | Azure Database for MySQL – Flexible Server | Online + Offline |

> ⚠️ **Exam Caveat — DMS (classic) and Azure Data Studio are retired:** **DMS (classic)** SQL Server scenarios, and its Standard / Premium SKUs, were retired on **March 15, 2026**. **Azure Data Studio**, and with it the Azure SQL Migration extension, was retired on **February 28, 2026**. Today you use **DMS** through the portal, PowerShell or CLI, the migration component in **SSMS**, or the **SQL Server enabled by Azure Arc** migration experience. If an answer option says "DMS Premium SKU" or "Azure Data Studio extension", it's describing retired tooling.

### SQL Server → Azure SQL Managed Instance options

| Option | When to use |
|--------|-------------|
| **Managed Instance link** | **Minimal downtime** (cutover in seconds). The **only true online migration to the Business Critical tier**. Read-only access to the replica during migration. No time limit. Uses distributed availability groups |
| **Log Replay Service (LRS)** | Online migration from backups in Blob Storage (log shipping). Max 30 days. Longer cutover, especially for Business Critical |
| **DMS** | Managed, guided online or offline migration (uses log shipping under the hood) |
| **Native backup / restore** | Simplest **offline** option: restore `.bak` files from Blob Storage |
| **Azure Arc migration** | Assess and migrate an Arc-enabled SQL Server to SQL MI directly in the portal |

> ⚠️ **Exam Caveat — Azure SQL Database: Offline Only with DMS:** DMS supports only **offline** migration to **Azure SQL Database**, so downtime starts when the migration starts. For near-zero downtime to Azure SQL Database, consider **transactional replication** or a third-party tool. If the scenario says **Azure SQL Managed Instance** with **minimal downtime**, the best answer is the **Managed Instance link**, with **LRS** or **DMS online** as alternatives.

### Non-SQL Server sources

| Source | Target | Tool |
|--------|--------|------|
| Oracle, Db2, MySQL, SAP ASE (Sybase), Access | SQL Server / Azure SQL | **SQL Server Migration Assistant (SSMA)** |
| PostgreSQL (on-prem / VM / other cloud) | Azure Database for PostgreSQL – Flexible Server | **Migration service in Azure Database for PostgreSQL** (online / offline) |
| Oracle | Azure Database for PostgreSQL | **Ora2Pg** + PostgreSQL migration guidance, not SSMA |

---

## SQL Assessment Tools

| Tool | Purpose |
|------|---------|
| **Azure Migrate SQL assessment** | Discover and assess SQL Server instances **at scale**: readiness, recommended target (SQL Database vs MI vs VM), SKU and monthly cost |
| **SQL Server enabled by Azure Arc** | Continuous migration assessment for Arc-enabled SQL Server instances; migrate to SQL MI from the portal |
| **SSMS migration component** | Assessment and migration of individual instances from SQL Server Management Studio |
| **Data Migration Assistant (DMA)** | Standalone tool to check compatibility of individual databases; superseded by the options above for Azure SQL migrations |
| **SQL Server Migration Assistant (SSMA)** | Convert and migrate **non-SQL Server** databases (Oracle, Db2, MySQL, SAP ASE, Access) to SQL Server or Azure SQL |

---

## Common Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Discover on-premises VMware estate without agents | **Azure Migrate appliance** (agentless) |
| Discover physical servers without installing agents | **Azure Migrate appliance** (WinRM / SSH) |
| Right-size Azure VMs based on actual usage | **Azure Migrate assessment** — performance-based sizing |
| Map dependencies between servers before migration | **Agentless dependency analysis** (VMware, Hyper-V, physical) |
| Migrate SQL Server to **Azure SQL MI** with minimal downtime | **Managed Instance link** (or LRS / DMS online) |
| Migrate SQL Server to **Azure SQL MI Business Critical** online | **Managed Instance link** |
| Migrate SQL Server to **Azure SQL Database** with minimal downtime | DMS supports only **offline** for SQL Database, so use transactional replication or plan for downtime |
| Assess SQL Server estate readiness and cost at scale | **Azure Migrate SQL assessment** |
| Validate migrated VMs before cutting over production | **Test Migration** (isolated VNet) |
| Migrate Oracle database to Azure SQL | **SSMA for Oracle** |
| Migrate Oracle database to Azure PostgreSQL | **Ora2Pg** (not SSMA) |
| Migrate IIS web apps to Azure App Service | **Azure Migrate web app migration** / App Service Migration Assistant |
| Migrate 5,000 VMware VMs at scale | **Azure Migrate** + agentless replication (waves of up to 500 concurrent VMs) |
| Migrate Hyper-V VMs — what to install? | **ASR provider + Recovery Services agent** on each Hyper-V host |
