# Vendor Lock-in Assessment Decision Tool

> **Purpose**: Evaluate backup platform portability and exit risk. Not a vendor comparison — a *portability audit*.
>
> **Usage**: Score each platform in use. High score = exit plan required. Revisit annually or at renewal.

---

## The Lock-in Spectrum

```
OPEN ──────────────────────────────────────────────────────────────────────── LOCKED
  │                    │                    │                    │
  ▼                    ▼                    ▼                    ▼
Restic/Rclone      Veeam/Commvault       Rubrik/Cohesity      Appliance-only
Borg/Kopia         (exportable formats)  (API but proprietary)  (no export, no API)
                                                │
                                                ▼
                                         SaaS-only (Druva, Metallic)
                                         (data in their cloud)
```

---

## Assessment Matrix

Score each factor 1 (Low Risk) to 5 (High Risk). **Total ≥ 16 = Exit Plan Required.**

| Factor | 1 — Portable | 2 — Mostly Portable | 3 — Moderate Friction | 4 — High Friction | 5 — Locked In |
|--------|--------------|---------------------|----------------------|-------------------|---------------|
| **Data Format** | Open standard (VMDK, RAW, SQL dump, .eml, MBOX) | Documented proprietary, tools exist | Undocumented but reverse-engineered | Proprietary, encrypted with vendor key | Opaque, no export path |
| **Restore Portability** | Restore to any hypervisor/cloud/target | Restore to major targets (VMware, Hyper-V, AWS, Azure) | Limited target matrix | Only to same vendor platform | Only to vendor appliance/cloud |
| **API/Automation** | Full REST + CLI + Terraform + Ansible | REST API covers 80%+ ops | Limited CLI, no Terraform | GUI only, minimal API | No programmatic access |
| **Contractual** | Month-to-month, free egress, no data hostage | Annual, reasonable egress, fair terms | Multi-year, high egress fees | Multi-year, punitive egress, hostage clauses | Perpetual, data cannot leave |
| **Skill Availability** | Commodity skills (Linux, SQL, S3) | Vendor cert common (Veeam VCP, etc.) | Niche cert, limited talent pool | Single-vendor training, rare | Only vendor PS can operate |
| **Metadata Portability** | Job config, schedules, retention exportable | Partial config export (XML/JSON) | Manual recreation required | Config locked in GUI | No config access |
| **Catalog/Index** | SQLite/JSON/CSV — queryable | Proprietary but documented API | Proprietary, limited API | Opaque database | No access |
| **Encryption Keys** | Customer-held (KMS/HSM/passphrase) | Customer option, vendor default | Vendor-managed, exportable | Vendor-managed, non-exportable | Vendor-only, key destruction on exit |

---

## Platform Scoring Worksheet

| Platform | Data Format | Restore Portability | API/Automation | Contractual | Skill Availability | Metadata | Catalog | Encryption Keys | **TOTAL** | Action |
|----------|-------------|---------------------|----------------|-------------|-------------------|----------|---------|-----------------|-----------|--------|
| Veeam B&R | | | | | | | | | | |
| Veeam M365 | | | | | | | | | | |
| Commvault | | | | | | | | | | |
| Rubrik | | | | | | | | | | |
| Cohesity | | | | | | | | | | |
| Druva | | | | | | | | | | |
| Metallic | | | | | | | | | | |
| Datto | | | | | | | | | | |
| MSP360 | | | | | | | | | | |
| Restic/Rclone | | | | | | | | | | |
| AWS Backup | | | | | | | | | | |
| Azure Backup | | | | | | | | | | |
| Wasabi/Backblaze (target) | N/A | N/A | N/A | | N/A | N/A | N/A | | | |

---

## Scoring Guide: What Each Total Means

| Total Score | Risk Level | Required Action |
|-------------|------------|-----------------|
| **8-12** | Low | Document export procedures; test annually |
| **13-16** | Moderate | Create exit runbook; budget migration effort; test export |
| **17-24** | High | **Exit plan mandatory**; negotiate contract terms; evaluate alternatives |
| **25-40** | Critical | **Immediate mitigation**; dual-write strategy; legal review |

---

## Exit Plan Template (For Scores ≥ 17)

```
EXIT PLAN: [Platform Name]
Client: ________________    Date: ________________    Review: ________________

TRIGGER CONDITIONS
------------------
☐ Contract renewal (≥ 90 days notice)
☐ Vendor acquisition / EOL announcement
☐ Price increase > 20%
☐ Critical feature gap unaddressed 12+ months
☐ Security incident / compliance failure
☐ MSP standardization initiative

MIGRATION TARGET
----------------
Primary: ________________    Secondary: ________________
Rationale: ________________________________________________

DATA MIGRATION STRATEGY
-----------------------
| Data Type | Volume | Export Method | Target Format | Est. Time | Validation |
|-----------|--------|---------------|---------------|-----------|------------|
| VM Images | | Veeam → VMDK/OVA | VMDK/RAW | | Hash verify |
| SQL Dumps | | Native SQL backup | .bak / .sql | | Restore test |
| M365 Data | | Veeam M365 → PST/EML | PST/EML/JSON | | Item count |
| File Data | | Rclone/S3 sync | Native files | | Spot check |
| Config/Jobs | | API export → JSON | Target platform | | Import test |

DEPENDENCIES & BLOCKERS
-----------------------
- Encryption keys: ________________ (Location: ________________)
- Vendor support required for: ________________
- Contractual notice period: ______ days
- Egress cost estimate: $______ (____ TB × $____/TB)
- Staff training required: ________________
- Parallel run period: ______ weeks

TIMELINE
--------
Week 1-2:  Export catalog/metadata, validate schemas
Week 3-6:  Pilot migration (Tier 3/4 systems first)
Week 7-10: Tier 1/2 migration (staggered, validated)
Week 11-12: Tier 0 / SaaS migration (highest care)
Week 13:   Cutover, decommission, contract termination

BUDGET
------
Export/egress: $______
Target platform (3 mo overlap): $______
Engineering time: ____ hrs × $____ = $______
Validation/testing: ____ hrs × $____ = $______
Contingency (20%): $______
**TOTAL: $______**

SIGN-OFF
--------
MSP Technical Lead: ________________  Date: ________________
Client Exec Sponsor: ________________  Date: ________________
```

---

## Contractual Red Flags (Review at Renewal)

| Clause | Why It Matters | Negotiation Target |
|--------|----------------|-------------------|
| **Data egress fees > $0.02/GB** | Makes exit prohibitively expensive | Cap at $0.01/GB or free |
| **No export API / GUI-only export** | Cannot automate migration | Require API access in contract |
| **Proprietary format, no documentation** | Vendor holds data hostage | Require format spec or conversion tool |
| **Auto-renewal > 30 days notice** | Trapped into another term | 90-day notice, no auto-renew |
| **Price escalation > CPI + 5%** | Unpredictable cost | Cap at CPI + 3% |
| **No SLA for export/restore performance** | Migration takes months | Define max export throughput |
| **Vendor can suspend access for "investigation"** | Ransomware-style leverage | Require court order for suspension |
| **No BYOK (Bring Your Own Key)** | Vendor controls encryption | Require customer-managed keys |

---

## Dual-Write / Bridge Strategy (For High-Lock-in Platforms)

> If you can't exit cleanly today, build the bridge while you plan the move.

| Approach | How It Works | Cost | Risk Reduction |
|----------|--------------|------|----------------|
| **Secondary backup to open target** | Primary → Veeam/Rubrik; Secondary → Restic/Rclone to S3/Wasabi | +20% storage | Full data copy in open format |
| **Periodic full export** | Monthly: export full VMs/DBs to open format on immutable storage | +10% storage + compute | Point-in-time recovery without vendor |
| **Catalog mirror** | Sync backup metadata (job config, schedules) to Git/CSV | Low | Faster reconfiguration on new platform |
| **SaaS backup redundancy** | Veeam M365 + MSP360/Keepit to same immutable bucket | +100% SaaS backup cost | Survive vendor outage/loss |

**Rule**: Never rely on a single vendor for the *only* copy of unrecoverable data.

---

## MSP Portfolio View

| Client | Primary Platform | Lock-in Score | Exit Plan? | Dual-Write? | Review Date |
|--------|-----------------|---------------|------------|-------------|-------------|
| | | | | | |
| | | | | | |

**Portfolio Rule**: No single platform > 60% of managed backup revenue without documented exit strategy.

---

*Decision Tool: Vendor Lock-in Assessment v1.0 | Chiron | Backup Advisor Skill | August 2026*
*Model: nvidia/nemotron-3-ultra-550b-a55b:free | Provider: openrouter | Type: Decision Framework*
*License: CC-BY-SA 4.0 — Share freely, attribute, adapt for your practice*