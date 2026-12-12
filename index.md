---
layout: home
title: AZ-305 Migration, HA & BCDR — Deep Dive
nav_order: 1
description: "AZ-305 Exam Prep — High Availability Design, Azure Backup, Site Recovery, Azure Migrate, AVS, and Migration Strategies: product overviews, RTO/RPO tables, decision trees, and exam caveats."
permalink: /
mermaid: true
---

# 🥽 AZ-305: Migration, HA & BCDR — Deep Dive
{: .no_toc }

**Study Notes & Exam Prep — 2026 Edition**
{: .fs-5 .fw-300 }

[![marcogrimaldi29.com](https://img.shields.io/badge/Blog-marcogrimaldi29.com-blue?logo=rss)](https://marcogrimaldi29.com)

[Start Studying →](/az-305-bcdr/01-high-availability/){: .btn .home-btn .home-btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }
[View on GitHub](https://github.com/marcogrimaldi29/az-305-bcdr){: .btn .home-btn .fs-5 .mb-4 .mb-md-0 }

> - 🎯 **Purpose:** Deep-dive study notes covering High Availability, Backup, Disaster Recovery, and Migration for the **AZ-305: Designing Microsoft Azure Infrastructure Solutions** exam — including Azure VMware Solution for hybrid migration scenarios.
> - 📅 **Version:** 2026: aligned with the [AZ-305 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305) (skills measured as of **April 17, 2026**)
> - ✍️ **Author:** [Marco Grimaldi](https://www.linkedin.com/in/marco-grimaldi29/)
> - 🌐 **Published:** [🥽 AZ-305: Migration, HA & BCDR — Deep Dive](https://marcogrimaldi29.com/az-305-bcdr/)
> - 🔗 **Companion repos:** [📘 AZ-305 Study Notes](https://marcogrimaldi29.com/az-305-study-notes/) · [🥽 AZ-305: Azure Compute Services — Deep Dive](https://marcogrimaldi29.com/az-305-compute/) · [🥽 AZ-305: Azure Messaging Services — Deep Dive](https://marcogrimaldi29.com/az-305-messaging/) · [🥽 AZ-305: Data & Analytics Services — Deep Dive](https://marcogrimaldi29.com/az-305-data-analytics/) · [📘 AZ-104 Study Notes](https://marcogrimaldi29.com/az-104-study-notes/)

---

## 🗺 What's in This Repository?

| File | Coverage | Open |
|------|----------|------|
| [🏗️ 01 — High Availability Design](01-high-availability.md) | HA vs DR, region pairs, AZs, SLA composition, load balancing, global routing, HA for compute, relational data (Azure SQL, MI, SQL on VM), and semi-structured/unstructured data (Storage redundancy, Cosmos DB) | [Read →](01-high-availability.md){: .btn .home-btn aria-label="Read 01 — High Availability Design" } |
| [💾 02 — Azure Backup](02-azure-backup.md) | Recovery Services Vault, Backup Vault, agents, policies, backup for compute, databases, and unstructured data, soft delete, immutable vault, cross-region restore, Business Continuity Center | [Read →](02-azure-backup.md){: .btn .home-btn aria-label="Read 02 — Azure Backup" } |
| [🔄 03 — Azure Site Recovery](03-azure-site-recovery.md) | Replication scenarios (incl. zone-to-zone), modernized VMware/physical architecture, Recovery Plans, RTO/RPO, test failover | [Read →](03-azure-site-recovery.md){: .btn .home-btn aria-label="Read 03 — Azure Site Recovery" } |
| [🔭 04 — Azure Migrate](04-azure-migrate.md) | Migrate Hub, discovery & assessment, appliance, agentless dependency analysis, server migration, database migration (DMS, MI link, SSMA) | [Read →](04-azure-migrate.md){: .btn .home-btn aria-label="Read 04 — Azure Migrate" } |
| [🌿 05 — Azure VMware Solution](05-azure-vmware-solution.md) | AVS SDDC, Gen 1 vs Gen 2, HCX, connectivity, SKUs, stretched clusters, integration | [Read →](05-azure-vmware-solution.md){: .btn .home-btn aria-label="Read 05 — Azure VMware Solution" } |
| [🗺️ 06 — Migration Strategies](06-migration-strategies.md) | Migration strategies (the Rs), Cloud Adoption Framework, Landing Zones, tool selection per workload, unstructured data migration | [Read →](06-migration-strategies.md){: .btn .home-btn aria-label="Read 06 — Migration Strategies" } |
| [📊 07 — Feature Comparison](07-feature-comparison.md) | HA vs DR, Backup vs ASR, migration tools, RTO/RPO spectrum | [Read →](07-feature-comparison.md){: .btn .home-btn aria-label="Read 07 — Feature Comparison" } |
| [🎯 08 — Exam Caveats & Cheatsheet](08-exam-caveats-cheatsheet.md) | Decision trees, exam traps, must-memorise numbers, final checklist | [Read →](08-exam-caveats-cheatsheet.md){: .btn .home-btn aria-label="Read 08 — Exam Caveats & Cheatsheet" } |

---

## 🔑 Why Migration, HA & BCDR Matters for AZ-305

This domain is explicitly tested across **two exam skill areas** and touches every layer of Azure architecture design:

- **Design business continuity solutions (15–20%):**
  - **Design solutions for backup and disaster recovery:** recovery solutions for Azure and hybrid workloads that meet recovery objectives, and backup and recovery for compute, databases, and unstructured data
  - **Design for high availability:** HA for compute, relational data, and semi-structured and unstructured data
- **Design infrastructure solutions (30–35%), under Design migrations:** evaluating a migration with the Cloud Adoption Framework, evaluating on-premises servers, data, and applications for migration, migrating workloads to IaaS and PaaS, migrating databases, and migrating unstructured data

> ⚠️ **The most common exam trap in this domain:** Confusing **High Availability** (staying up during failures) with **Disaster Recovery** (recovering after a failure). HA is about eliminating single points of failure. DR is about restoring service when HA has already failed. These require different services, different RPO/RTO targets, and different cost profiles.

---

## ⚡ Quick Navigation

| I need to know… | Go to |
|-----------------|-------|
| HA vs DR — the key distinction | [01 — HA § HA vs DR](01-high-availability.md#ha-vs-dr) |
| Recovery Services Vault vs Backup Vault | [02 — Backup § Vault Types](02-azure-backup.md#vault-types) |
| ASR replication scenarios | [03 — ASR § Supported Scenarios](03-azure-site-recovery.md#supported-scenarios) |
| Azure Migrate tooling overview | [04 — Migrate § Migrate Hub](04-azure-migrate.md#azure-migrate-hub) |
| AVS connectivity options | [05 — AVS § Connectivity](05-azure-vmware-solution.md#connectivity) |
| Migration strategies (the Rs) | [06 — Strategies § Migration Strategies](06-migration-strategies.md#the-7-rs) |
| Unstructured data migration tools | [06 — Strategies § Unstructured Data Migration](06-migration-strategies.md#unstructured-data-migration) |
| HA for Azure SQL, Storage, Cosmos DB | [01 — HA § HA for Relational Data](01-high-availability.md#ha-relational-data) |
| Database backup options | [02 — Backup § Database Backup](02-azure-backup.md#database-backup) |
| Backup vs ASR — which to use | [07 — Comparison § Backup vs ASR](07-feature-comparison.md#backup-vs-asr) |
| All exam traps in one place | [08 — Exam Caveats](08-exam-caveats-cheatsheet.md) |

---

## 📈 Analytics

This site uses **[Umami](https://umami.is/)** for privacy-friendly analytics.

---

## © Credits & Acknowledgements

The **[Just the Docs](https://github.com/just-the-docs/just-the-docs)** theme is used for a clean, documentation-style layout. Licensed under [MIT](https://opensource.org/license/MIT).

Created with the help of AI. Models used: several versions of **[Claude Sonnet](https://www.anthropic.com/claude/sonnet)** and **[Claude Opus](https://www.anthropic.com/claude/opus)**. The content has been reviewed and edited by the author for accuracy and clarity, but may contain errors. Always verify against the latest [Microsoft documentation](https://learn.microsoft.com/en-us/azure/).

> *Not affiliated with or endorsed by Microsoft.*