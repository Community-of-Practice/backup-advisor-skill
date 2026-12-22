# RTO/RPO Reality Check Decision Tool

> **Purpose**: Expose the gap between *documented* recovery objectives and *validated* recovery capability.
>
> **Usage**: Complete during Quarterly Business Review or pre-engagement assessment. One row per tier/system group.

---

## The Core Problem

| Claimed | Validated | Reality |
|---------|-----------|---------|
| "4-hour RTO" | Never tested at production scale | Unknown — likely 8-24 hours |
| "1-hour RPO" | Hourly incrementals, but VSS fails silently | Actual RPO: 24+ hours |
| "We test annually" | One scripted VM restore in lab | Doesn't prove production recovery |

**Documented RTO/RPO = Aspiration. Validated RTO/RPO = Evidence.**

---

## Reality Check Matrix

| Tier | System Group | Claimed RTO | Claimed RPO | Last Validated RTO | Last Validated RPO | Test Date | Test Conditions | Gap | Risk |
|------|--------------|-------------|-------------|-------------------|-------------------|-----------|-----------------|-----|------|
| 0 | AD/DNS/PKI | 1 hr | 15 min | | | | | | |
| 0 | Core DB (ERP) | 1 hr | 15 min | | | | | | |
| 1 | App Servers | 4 hr | 1 hr | | | | | | |
| 1 | File Shares | 4 hr | 1 hr | | | | | | |
| 1 | Email (on-prem) | 4 hr | 1 hr | | | | | | |
| 2 | Dev/Test | 24 hr | 4 hr | | | | | | |
| 2 | Monitoring | 24 hr | 4 hr | | | | | | |
| 3 | Workstations | 72 hr | 24 hr | | | | | | |
| SaaS | M365 Exchange | N/A | 1 hr | | | | | | |
| SaaS | M365 SharePoint | N/A | 1 hr | | | | | | |
| SaaS | M365 Teams | N/A | 1 hr | | | | | | |
| SaaS | Salesforce | N/A | 4 hr | | | | | | |

---

## Validation Evidence Requirements

### For Each Claimed RTO, You Must Have:
- [ ] **Timed restore test** at production data volume
- [ ] **Operator rotation** — not the backup admin
- [ ] **Isolated network** — no production dependencies
- [ ] **Dependency chain validated** — AD before DNS before SQL before App
- [ ] **Evidence package** — screenshots, logs, video, hash verification
- [ ] **Completed within RTO** — wall-clock time, not "restore job finished"

### For Each Claimed RPO, You Must Have:
- [ ] **Backup job success rate** > 99.9% over 90 days
- [ ] **Application consistency verified** — VSS writer status, SQL log backup chain unbroken
- [ ] **No silent gaps** — job success but zero bytes transferred, truncated logs
- [ ] **Offsite replication lag** measured and < RPO
- [ ] **SaaS backup frequency** matches RPO (not all SaaS backups run hourly)

---

## Common Gap Patterns

| Pattern | Claimed | Actual | Root Cause | Fix |
|---------|---------|--------|------------|-----|
| **Lab-only testing** | 4 hr RTO | 12+ hr | Restore to clean lab, not production-like env | Test to isolated production-mirror VLAN |
| **Backup admin only** | 1 hr RTO | 6+ hr | Only one person knows the process | Rotate operators; runbooks must work cold |
| **Dependency ignorance** | 1 hr RTO | 8 hr | Restored SQL but forgot AD/DNS/certs | Dependency map + ordered restore runbook |
| **SaaS RPO fantasy** | 1 hr RPO | 24 hr | SaaS backup runs daily, not hourly | Configure hourly; verify API limits allow it |
| **VSS silent failure** | 15 min RPO | 24 hr | SQL VSS writer failed; job shows success | Monitor writer state; alert on failure |
| **Offsite bandwidth** | 4 hr RTO | 20 hr | 2 TB restore over 100 Mbps link | Seed / pre-stage / upgrade link / local cache |
| **Credential dependency** | 1 hr RTO | ∞ | Backup console needs IdP; IdP down | Break-glass local auth; test quarterly |

---

## Test Condition Documentation

> Every restore test must record **conditions** — a test under ideal conditions ≠ production reality.

| Condition | Ideal (Lab) | Realistic (Production) | Your Last Test |
|-----------|-------------|------------------------|----------------|
| Network | 10 Gbps LAN | 1 Gbps / VPN / 100 Mbps WAN | |
| Target Hardware | Identical spec | Dissimilar / cloud / older | |
| Operator | Backup admin (author) | On-call tech (never did it) | |
| Dependencies | Pre-staged / mocked | Must restore in order | |
| Credentials | Cached / known | Break-glass / vault / unknown | |
| Time Pressure | None | "CEO watching, customers screaming" | |
| Data Volume | 100 GB sample | Full production (2-50 TB) | |
| Encryption | Keys available | Keys in HSM / vault / lost | |

---

## Quarterly Reality Check Questions

Ask these in every QBR. Document answers.

1. **Which tier's RTO/RPO was *actually* tested this quarter?** (Not "monitored" — *tested*)
2. **What was the largest single restore by volume? How long did it take?**
3. **Which test failed or missed its RTO? What was the root cause?**
4. **Did the operator need help from the backup admin? If yes, runbook failed.**
5. **Was SaaS granular restore tested (single email, single Teams message)?**
6. **Was offsite/immutable restore tested without primary network/IdP?**
7. **Did any backup job show "success" but transfer 0 bytes / skip VSS?**
8. **Has the dependency restore order been validated end-to-end?**
9. **Are there systems with *no* claimed RTO/RPO? (Unprotected by design)**
10. **What changed this quarter that invalidates last quarter's validation?** (New app, migrated DB, changed storage, new SaaS)

---

## Output: Gap Report (Client-Facing)

```
RTO/RPO REALITY CHECK — Q3 2026
Client: Acme Corp
Reviewer: J. Smith, MSP vCIO

SUMMARY
-------
Tier 0 (AD/DNS):     Claimed 1hr / Validated 47min ✅  (Tested 2026-07-15)
Tier 0 (ERP DB):     Claimed 1hr / Validated UNTESTED ❌  (Last test 2025-11)
Tier 1 (App/File):   Claimed 4hr / Validated 3.2hr ✅  (Tested 2026-06-20)
Tier 1 (Email):      Claimed 4hr / Validated UNTESTED ❌  (Never tested)
SaaS (M365):         Claimed 1hr RPO / Validated 24hr ❌  (Daily job only)
SaaS (Teams):        Claimed covered / Validated NO ✅    (Structure not backed up)

TOP 3 GAPS
----------
1. ERP DB: No restore test in 8 months. VSS writer status unmonitored.
2. M365: RPO 24x worse than claimed. Teams structure unprotected.
3. Email: On-prem Exchange never restore-tested. Dependency on AD unvalidated.

RECOMMENDED ACTIONS
-------------------
P0: Schedule ERP DB cold restore by 2026-08-15 (rotated operator)
P0: Enable hourly M365 backup; test Teams channel restore
P1: Schedule Exchange restore drill; validate AD→Exchange dependency
```

---

*Decision Tool: RTO/RPO Reality Check v1.0 | Chiron | Backup Advisor Skill | August 2026*
*Model: nvidia/nemotron-3-ultra-550b-a55b:free | Provider: openrouter | Type: Decision Framework*
*License: CC-BY-SA 4.0 — Share freely, attribute, adapt for your practice*