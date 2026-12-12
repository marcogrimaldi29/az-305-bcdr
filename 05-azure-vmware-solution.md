---
layout: default
title: "05 — Azure VMware Solution"
nav_order: 6
description: "Deep dive into Azure VMware Solution — SDDC, HCX, connectivity, SKUs, stretched clusters, and integration."
permalink: /05-azure-vmware-solution/
mermaid: true
---

# 🌿 Azure VMware Solution (AVS)
{: .no_toc }

**Run VMware workloads natively on Azure — lift-and-shift without refactoring**
{: .fs-5 .fw-300 }

[← Back to Home](/az-305-bcdr/){: .back-to-home }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Product Overview

Azure VMware Solution (AVS) is a **Microsoft first-party service** that provides a fully managed **VMware Software-Defined Data Centre (SDDC)** on dedicated Azure bare-metal infrastructure. AVS runs the full VMware Cloud Foundation stack (vSphere, vSAN, NSX and HCX) — allowing organisations to extend or migrate VMware workloads to Azure **without changing VM formats, management tools, or operational processes**.

AVS is the correct answer when the scenario involves VMware workloads that cannot be refactored or re-platformed — particularly when VMware-specific features (vSphere HA, DRS, vSAN, NSX microsegmentation) must be preserved.

```mermaid
flowchart LR
    subgraph OnPrem["On-Premises VMware"]
        VCENTER["vCenter Server"]
        ESXI["ESXi Hosts"]
        VSAN_OP["vSAN Datastore"]
        NSX_OP["NSX"]
        HCX_OP["HCX Connector\n(on-prem side)"]
    end
    subgraph AVS["Azure VMware Solution Private Cloud"]
        VCENTER_A["vCenter Server\n(Azure-managed)"]
        ESXI_A["AV-series Bare Metal Hosts"]
        VSAN_A["vSAN Datastore\n(NVMe SSDs)"]
        NSX_A["NSX\n(microsegmentation)"]
        HCX_A["HCX Cloud\n(Azure side)"]
    end
    subgraph Azure["Azure Native Services"]
        ANF["Azure NetApp Files\n(external datastore)"]
        MON["Azure Monitor"]
        KV["Key Vault"]
        ADB["Azure AD / Entra ID"]
        BACKUP["Azure Backup / ASR"]
    end
    subgraph Conn["Connectivity"]
        ER["ExpressRoute\n(Gen 1 — required)"]
        GR["Global Reach\n(on-prem ↔ AVS)"]
        VPN["VPN Gateway\n(alternative)"]
    end
    OnPrem <-->|HCX Migration| AVS
    OnPrem <-->|Connectivity| Conn
    Conn <--> AVS
    AVS <--> Azure
```

Diagram: on-premises VMware connects to an Azure VMware Solution private cloud through HCX and through ExpressRoute, Global Reach or VPN, and the private cloud uses Azure native services.
{: .diagram-caption}

---

## Core Components

### VMware Stack in AVS

| Component | Role |
|-----------|------|
| **vSphere / ESXi** | Hypervisor layer — same version as on-premises |
| **vCenter Server** | VM lifecycle management — Azure manages the vCenter infrastructure |
| **vSAN** | Software-defined storage using NVMe SSDs built into each host |
| **NSX** (formerly NSX-T) | Software-defined networking and microsegmentation; replaces physical switches |
| **VMware HCX** | Live migration, bulk migration, and WAN optimisation between on-prem and AVS (Enterprise edition included at no extra cost) |

### Private Cloud

AVS deploys into an **AVS Private Cloud** — a logically isolated SDDC environment in Azure. Each private cloud contains:

- At least 3 hosts per cluster (minimum cluster size for vSAN)
- Up to 16 hosts per cluster
- Up to 12 clusters per private cloud (max 96 hosts total per private cloud)

### Gen 1 vs Gen 2 Private Clouds

| Feature | AVS Gen 1 | AVS Gen 2 |
|---------|-----------|-----------|
| **Network model** | Dedicated hardware connected through a **managed ExpressRoute circuit** | Deployed **directly inside an Azure VNet** |
| **ExpressRoute to Azure VNets** | ✅ Required (managed circuit + ExpressRoute gateway) | ❌ Not required — native VNet connectivity |
| **Host SKUs** | AV36, AV36P, AV48, AV52, AV64 | **AV64 only** |
| **vSAN architecture** | OSA (ESA on AV48 / AV64) | **ESA** |
| **Stretched clusters** | ✅ (AV36, AV36P, AV52) | ❌ Not supported (single AZ) |
| **Minimum hosts** | 3 | 3 |

> ⚠️ **Exam Caveat — Minimum 3 Hosts:** An AVS private cloud requires a **minimum of 3 bare-metal hosts**. This is driven by vSAN quorum requirements. If the scenario asks about the smallest AVS deployment, the answer is 3 hosts.

---

## SKUs

| SKU | Cores | RAM | Raw Storage | Use Case |
|-----|-------|-----|-------------|---------|
| **AV36** | 36 cores (Intel) | 576 GB | 15.20 TB SSD + 3.2 TB NVMe cache | General purpose |
| **AV36P** | 36 cores (Intel) | 768 GB | 19.20 TB NVMe + 1.5 TB cache | Memory / storage intensive |
| **AV48** | 48 cores (Intel Xeon Gold) | 1,024 GB | 25.6 TB NVMe (vSAN ESA) | Balanced, newer-generation |
| **AV52** | 52 cores (Intel) | 1,536 GB | 38.40 TB NVMe + 1.5 TB cache | Large databases, memory-heavy workloads |
| **AV64** | 64 cores (Intel Xeon Platinum) | 1,024 GB | 15.36 TB (OSA) / 19.25 TB (ESA) NVMe | Higher density; **the only SKU in Gen 2** |

> ⚠️ **Exam Caveat — AV64 in Gen 1:** In a **Gen 1** private cloud, you can only add an AV64 cluster to a private cloud that already has a cluster of at least 3 hosts on another SKU (AV36, AV36P, AV48 or AV52). In **Gen 2**, AV64 is the only SKU and needs no other cluster.

---

## Connectivity
{: #connectivity }

Connectivity is **one of the most exam-tested aspects of AVS**.

| Connection Type | Purpose | Required? |
|----------------|---------|-----------|
| **AVS managed ExpressRoute circuit** (Gen 1) | Connects the private cloud to an Azure VNet through an ExpressRoute gateway; included at no extra charge | ✅ **Required for Gen 1** |
| **Native VNet integration** (Gen 2) | Private cloud is deployed inside your VNet; reach Azure services directly | Built in — no ExpressRoute needed |
| **ExpressRoute Global Reach** | Connect an on-premises ExpressRoute circuit directly to the AVS circuit | Recommended for on-prem ↔ AVS (Gen 1) |
| **VPN Gateway / Azure Virtual WAN** | Site-to-site VPN from on-premises when ExpressRoute isn't available | Optional |

> ⚠️ **Exam Caveat — ExpressRoute is Required in Gen 1 only:** A **Gen 1** private cloud always connects to Azure VNets through its **managed ExpressRoute circuit**, and you can't replace that with a VPN. A **Gen 2** private cloud is deployed **inside an Azure VNet**, so it needs no ExpressRoute circuit to reach Azure services. If the scenario doesn't mention the generation, the classic exam answer is still **ExpressRoute**.

> ⚠️ **Exam Caveat — Global Reach for On-Premises:** To connect **on-premises VMware** directly to a Gen 1 private cloud over ExpressRoute, use **ExpressRoute Global Reach**. It links your on-premises ExpressRoute circuit to the AVS managed circuit. Without Global Reach, traffic from on-prem to AVS must transit through an Azure VNet (hairpin), adding latency.

---

## VMware HCX

**VMware HCX** (Hybrid Cloud Extension) is included with AVS and enables **seamless migration** between on-premises vSphere environments and AVS.

### HCX Migration Types

| Migration Type | Description | Downtime | Use Case |
|---------------|-------------|----------|---------|
| **HCX vMotion** | Live migration of a running VM, one at a time (serial) | None | Small numbers of critical VMs |
| **HCX Cold Migration** | Migrate a powered-off VM | VM must be off | Dev/test, non-critical VMs |
| **HCX Bulk Migration** | Migrate many VMs in parallel using replication; switchover during a maintenance window (VM reboot) | Brief (reboot) | **Largest scale** migration waves |
| **HCX Replication Assisted vMotion (RAV)** | Parallel replication with a vMotion switchover | None | Scale + zero downtime |
| **HCX OS Assisted Migration (OSAM)** | Migrates guests from **non-vSphere hypervisors (Hyper-V, KVM)** using an agent in the guest | Brief (reboot) | Hyper-V / KVM VMs → AVS |

> ⚠️ **Exam Caveat — HCX vMotion vs Bulk Migration:** HCX vMotion moves **one VM at a time** with zero downtime, so it suits a few critical VMs. HCX Bulk Migration moves **hundreds of VMs in parallel**, but the final switchover reboots the VMs, so plan a maintenance window. If you need both scale and zero downtime, use **Replication Assisted vMotion (RAV)**.

---

## High Availability in AVS

| Feature | Detail |
|---------|--------|
| **vSphere HA** | Automatic VM restart on host failure — same as on-premises behaviour |
| **vSAN stretched clusters** (Gen 1) | Synchronous replication across two AZs within a region — protects against AZ failure |
| **Azure SLA** | **99.9%** for AVS private cloud |
| **Host remediation** | Microsoft monitors host health and replaces failed hosts automatically |

### vSAN Stretched Clusters

A vSAN stretched cluster spans **two Availability Zones**, with a Microsoft-managed **witness in a third zone**, and replicates data **synchronously** between the zones:

| Feature | Detail |
|---------|--------|
| Availability | **Gen 1 only**, on AV36, AV36P and AV52 hosts, in selected regions |
| Minimum hosts | **6** (3 in each AZ), scaled in **pairs**, up to 16 per cluster |
| Witness | Managed by Microsoft, in a third AZ |
| Replication | Synchronous (RPO = 0) |
| Failover | Automatic (vSphere HA) |
| SLA | **99.99%**, for VMs using a **dual-site mirroring** storage policy |

> ⚠️ **Exam Caveat — Stretched Clusters for 99.99% SLA:** A standard AVS private cloud has a **99.9%** SLA. For **99.99%**, deploy a **vSAN stretched cluster** across two AZs and apply a **dual-site mirroring** storage policy to the VMs. This is the VMware-native equivalent of Availability Zones. Stretched clusters are **not** available in Gen 2.

---

## Integration with Azure Native Services

| Azure Service | Integration |
|--------------|-------------|
| **Azure Monitor** | Metrics and logs from AVS components (vCenter, ESXi, NSX) |
| **Microsoft Defender for Cloud** | Security posture management for AVS VMs |
| **Azure Backup** | MABS backup of VMs running in AVS (or third-party / VMware partner solutions) |
| **Azure Site Recovery** | Replicate AVS VMs to Azure IaaS (for workload modernisation DR) |
| **Azure NetApp Files** | External NFS datastore for AVS — supplement vSAN with ANF |
| **Entra ID (Azure AD)** | SSO and RBAC for AVS management |
| **Azure Arc** | Manage AVS VMs as Arc-enabled servers for Azure policy compliance |

---

## AVS vs Azure Migrate for VMware

| Dimension | Azure VMware Solution | Azure Migrate (VM rehost) |
|-----------|----------------------|--------------------------|
| **VM format** | VMware VMDK — unchanged | Converted to Azure Managed Disk |
| **Management tool** | vCenter — unchanged | Azure Portal / ARM |
| **Networking** | NSX — unchanged | Azure VNet |
| **Refactoring required** | ❌ None | ❌ None (rehost) |
| **VMware feature dependency** | ✅ Preserves vSphere HA, DRS, vSAN | ❌ Lost after migration |
| **Migration time** | Fast (HCX vMotion — live) | Moderate (replicate + cutover) |
| **Ongoing cost** | Higher (dedicated bare metal) | Lower (standard Azure VM pricing) |
| **Best for** | VMware-dependent apps, regulatory (same VMDK), large estates | Modernisation path, cloud-native target |

---

## Common Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Migrate VMware VMs without changing VM format or tools | **Azure VMware Solution (AVS)** |
| Connect AVS (Gen 1) private cloud to Azure services | **ExpressRoute** (managed circuit, required) |
| Deploy AVS directly into an existing VNet without ExpressRoute | **AVS Gen 2** (AV64) |
| Connect on-premises VMware directly to AVS | **ExpressRoute Global Reach** |
| Live migrate individual running VMs with zero downtime | **HCX vMotion** |
| Migrate 500 VMs in parallel | **HCX Bulk Migration** or **HCX RAV** |
| Migrate Hyper-V or KVM VMs into AVS | **HCX OS Assisted Migration (OSAM)** |
| AVS 99.99% SLA requirement | **vSAN Stretched Clusters** across two AZs (Gen 1, dual-site mirroring) |
| Minimum hosts for an AVS private cloud | **3 hosts** (6 for a stretched cluster) |
| Add external storage to AVS beyond vSAN | **Azure NetApp Files** (NFS datastore) |
| Apply Azure Policy to VMs running in AVS | **Azure Arc** (Arc-enabled servers) |
| VMware-dependent app cannot be refactored | **AVS** (not standard Azure VM migration) |
