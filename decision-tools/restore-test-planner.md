# Restore Test Planner Decision Tool

> **Purpose**: Quarterly planner to ensure restore tests are executed, varied, rotated, and documented. Prevents "we test annually" theater.
>
> **Usage**: Complete at quarterly planning. Assign owners, dates, evidence requirements. Track completion.

---

## The Testing Mandate

> **If you haven't restored it, you don't know if you can.**
>
> **If only the backup admin has restored it, you have a bus factor.**
>
> **If you tested it in a clean lab, you haven't tested production reality.**

---

## Quarterly Test Plan Template

| Quarter | Week | Test Type | System / Tier | Operator | Evidence Required | Status | Notes |
|---------|------|-----------|---------------|----------|-------------------|--------|-------|
| Q1 | 1-2 | | | | | ☐ Planned | |
| Q1 | 3-4 | | | | | ☐ Planned | |
| Q1 | 5-6 | | | | | ☐ Planned | |
| Q1 | 7-8 | | | | | ☐ Planned | |
| Q1 | 9-10 | | | | | ☐ Planned | |
| Q1 | 11-12 | | | | | ☐ Planned | |
| Q1 | 13 | **Quarterly Review** | — | MSP Lead | Gap report, remediation tickets | ☐ | |

**Minimum per Quarter (Per Client):**
- [ ] 1 × Tier 0 VM restore (rotated operator)
- [ ] 1 × Tier 1 VM restore (rotated operator)
- [ ] 1 × SaaS granular restore (M365/Google/Salesforce)
- [ ] 1 × Offsite/immutable restore test (without primary network/IdP)
- [ ] 1 × File-level restore (random file, random age)
- [ ] 1 × Credential recovery / break-glass drill

---

## Annual Test Coverage Map

> Ensure every tier and test type gets coverage over 4 quarters.

| Test Type | Tier 0 | Tier 1 | Tier 2 | Tier 3 | SaaS | Frequency | Q1 | Q2 | Q3 | Q4 |
|-----------|--------|--------|--------|--------|------|-----------|----|----|----|----|
| **Full VM Restore** | ✅ | ✅ | ✅ | | | Quarterly | | | | |
| **File-Level Restore** | ✅ | ✅ | ✅ | ✅ | | Monthly | | | | |
| **Database PITR** | ✅ | ✅ | | | | Quarterly | | | | |
| **Bare Metal** | ✅ | | | | | Semi-annual | | | | |
| **App Stack (Multi-VM)** | ✅ | | | | | Annual | | | | |
| **SaaS Granular** | | | | | ✅ | Monthly | | | | |
| **Offsite/Immutable** | ✅ | ✅ | | | | Quarterly | | | | |
| **Credential Recovery** | ✅ | ✅ | ✅ | | | Quarterly | | | | |
| **DR Failover** | ✅ | | | | | Annual | | | | |

**Color Code**: ✅ = Required  |  ⚪ = Optional  |  Blank = Not Applicable

---

## Operator Rotation Rules

> **Never let the same person test the same system twice in a row.**

| Rule | Why | Enforcement |
|------|-----|-------------|
| Rotate Tier 0 operator quarterly | Bus factor; fresh eyes catch runbook gaps | Track in planner; flag repeats |
| No backup admin tests their own backups | Author bias; runbook must work cold | Assign from NOC/on-call pool |
| Include junior tech annually | Knowledge transfer; succession | Pair with senior; document learning |
| Cross-train across clients (MSP) | Redundancy; shared practices | Quarterly cross-client drill |
| Client IT participates annually | Co-ownership; validates their access | Invite to Tier 1/2 test |

### Operator Pool Tracker

| Technician | Tier 0 Tested | Tier 1 Tested | SaaS Tested | Offsite Tested | Cred Drill | Last Test |
|------------|---------------|---------------|-------------|----------------|------------|-----------|
| | | | | | | |
| | | | | | | |

---

## Evidence Package Standards

> **No evidence = no test.** Every test produces a standardized evidence package.

### Required Artifacts (All Tests)
- [ ] **Test Plan** (filled from runbook template)
- [ ] **Execution Log** (timestamped steps, duration)
- [ ] **Validation Results** (health checks, hash verification, screenshots)
- [ ] **Video Recording** (Tier 0 and DR tests — full restore + validation)
- [ ] **Signed Attestation** (tester + observer)

### Evidence Package Structure
```
/client-evidence/<client>/restore-tests/
├── 2026-Q1/
│   ├── 2026-01-15_tier0-ad-restore/
│   │   ├── test-plan.md
│   │   ├── execution-log.md
│   │   ├── screenshots/
│   │   ├── video.mp4
│   │   ├── hash-verification.txt
│   │   └── signoff.pdf
│   ├── 2026-02-10_saas-m365-mailbox/
│   │   └── ...
│   └── quarterly-summary.md
```

### Quarterly Summary (Required)
```
QUARTERLY RESTORE TEST SUMMARY — Q1 2026
Client: ________________

TESTS EXECUTED
--------------
| Date | Type | System | Tier | Operator | Duration | RTO Target | Result |
|------|------|--------|------|----------|----------|------------|--------|
|      |      |        |      |          |          |            |        |

METRICS
-------
- Tests Planned: ____
- Tests Executed: ____
- Tests Passed: ____
- Tests Failed: ____
- Tests Partial: ____
- Operator Rotation: ✅ / ❌ (repeat operator?)
- Evidence Complete: ✅ / ❌ (missing artifacts?)

FAILURES & REMEDIATION
----------------------
| Test | Failure | Root Cause | Remediation | Owner | Due | Status |
|------|---------|------------|-------------|-------|-----|--------|

TRENDS
------
- RTO Trend: Improving / Stable / Declining
- Pass Rate Trend: Improving / Stable / Declining
- New Gaps Identified: ________________

NEXT QUARTER PRIORITIES
-----------------------
1. ________________
2. ________________
3. ________________

SIGN-OFF: ________________  DATE: ________________
```

---

## Test Scheduling Constraints

| Constraint | Guidance |
|------------|----------|
| **Production impact** | Restore to isolated VLAN; never to production |
| **Change windows** | Avoid client change freeze periods |
| **Backup windows** | Don't conflict with backup jobs (usually nights) |
| **Operator availability** | Schedule with on-call rotation 2 weeks out |
| **Evidence review** | Allow 2 days for MSP lead to review before QBR |
| **Client coordination** | Client IT invited for Tier 1/2; Exec summary for Tier 0 |

---

## Common Scheduling Anti-Patterns

| Anti-Pattern | Symptom | Fix |
|--------------|---------|-----|
| **All tests in week 13** | "We'll do it before QBR" | Distribute across weeks 1-12 |
| **Same operator every time** | "Only Sarah knows Veeam" | Enforce rotation; cross-train |
| **Only file-level tests** | "VM restores take too long" | Tier 0/1 VM restores are mandatory |
| **No SaaS tests** | "Veeam handles it" | Monthly granular SaaS restore required |
| **No offsite tests** | "Bandwidth too slow" | That's the point — test the constraint |
| **No cred drills** | "We have the password in KeePass" | Test break-glass without KeePass |

---

## Integration with Runbooks

> Each test validates a specific runbook. If runbook fails, **update runbook immediately.**

| Test Type | Runbook Validated | Update Trigger |
|-----------|-------------------|----------------|
| Tier 0 VM | `restore-tier0-ad.md`, `restore-tier0-sql.md` | Any step mismatch |
| Tier 1 VM | `restore-tier1-app.md`, `restore-tier1-files.md` | Any step mismatch |
| Database PITR | `restore-db-pitr.md` | Any step mismatch |
| Bare Metal | `restore-baremetal.md` | Any step mismatch |
| SaaS Granular | `restore-saas-m365.md`, `restore-saas-salesforce.md` | Any step mismatch |
| Offsite/Immutable | `restore-offsite.md` | Any step mismatch |
| Credential Recovery | `credential-breakglass.md` | Any step mismatch |

**Rule**: Runbook version increments on every test. `v1.0 → v1.1 → v1.2`

---

## MSP Portfolio Roll-Up (Quarterly)

| Client | Tier 0 Test | Tier 1 Test | SaaS Test | Offsite Test | Cred Drill | Pass Rate | Trend | Next Q Focus |
|--------|-------------|-------------|-----------|--------------|------------|-----------|-------|--------------|
| | | | | | | | | |
| | | | | | | | | |

**Portfolio Health Indicators:**
- **Green**: All clients ≥ 80% pass rate, all mandatory tests done
- **Yellow**: 1-2 clients missing mandatory tests, remediation in progress
- **Red**: > 2 clients missing Tier 0 tests, or systemic failures

---

*Decision Tool: Restore Test Planner v1.0 | Chiron | Backup Advisor Skill | August 2026*
*Model: nvidia/nemotron-3-ultra-550b-a55b:free | Provider: openrouter | Type: Planning Framework*
*License: CC-BY-SA 4.0 — Share freely, attribute, adapt for your practice*