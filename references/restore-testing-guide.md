# Restore Testing Guide

> **Purpose**: Practical reference for MSPs to design, execute, and document restore tests that prove recoverability — not just backup completion.

---

## Why Restore Testing Is Different from Backup Monitoring

| Backup Monitoring | Restore Testing |
|-------------------|-----------------|
| Job succeeded/failed | Data is recoverable, consistent, usable |
| Alerts on failure | Validates success criteria |
| Vendor-reported metrics | Operator-verified outcomes |
| Continuous | Periodic, deliberate, varied |
| "Green checkmark" | "Application starts, data matches, users can work" |

**Green checkmarks are noise. Restore test logs are signal.**

---

## Restore Test Taxonomy

| Test Type | Scope | Frequency | Who | Purpose |
|-----------|-------|-----------|-----|---------|
| **File-Level** | Single file/folder | Monthly | Backup admin | Verify granular recovery, permissions, ACLs |
| **VM/Instance** | Full VM restore | Quarterly | On-call tech | Validate boot, network, app start, RTO |
| **Database** | SQL/PostgreSQL/MySQL/Mongo restore | Quarterly | DBA or trained tech | Point-in-time, transaction log replay, consistency |
| **Bare Metal** | Physical server → dissimilar hardware | Semi-annually | Senior tech | Driver injection, boot config, hardware abstraction |
| **Application Stack** | Multi-VM app (AD + SQL + Web) | Annually | Team drill | Dependency order, certs, DNS, integration |
| **SaaS Granular** | M365 mailbox item, SharePoint file version, Teams message | Monthly | Backup admin | Verify SaaS backup coverage, fidelity, speed |
| **Offsite/Immutable Access** | Restore from immutable/offsite target | Quarterly | Backup admin | Credential isolation, network path, speed |
| **Credential Recovery** | Break-glass procedure for backup console | Quarterly | Manager + tech | Validate emergency access without primary IdP |

---

## Test Design Template

```
RESTORE TEST PLAN
─────────────────
Client: ________________________
Tier: _____ (0=Critical, 1=High, 2=Standard, 3=Archive, 4=SaaS)
System: ________________________
Claimed RTO: _____  Claimed RPO: _____

TEST CONFIGURATION
──────────────────
Restore Target: [ ] Isolated VLAN  [ ] Original network  [ ] Cloud DR site
Restore Operator: ________________ (NOT the backup admin)
Credentials Used: [ ] Break-glass  [ ] Standard admin  [ ] Delegated
Data Point: [ ] Latest  [ ] -7 days  [ ] -30 days  [ ] Specific: ___________

SUCCESS CRITERIA
────────────────
☐ System boots / service starts
☐ Application responds to health check
☐ Data integrity verified (checksum / hash / row count / app-level check)
☐ Permissions/ACLs intact
☐ Network connectivity functional
☐ Dependencies resolved (AD, DNS, certs, licenses)
☐ Completed within RTO: _____ minutes/hours
☐ Evidence captured: screenshots, logs, video, hashes

EXECUTION LOG
─────────────
Start: _______________  End: _______________  Duration: _______________
Operator: _______________  Observer: _______________
Result: [ ] PASS  [ ] FAIL  [ ] PARTIAL

FAILURE DETAILS (if any)
────────────────────────
Step failed: ________________________________________
Error: _____________________________________________
Root cause: ________________________________________
Remediation: _______________________________________
Retest date: _______________

EVIDENCE
────────
☐ Screenshots saved to: ____________________________
☐ Video recording: _________________________________
☐ Hash verification: _______________________________
☐ Logs exported: ___________________________________
☐ Signed off by: ___________________________________
```

---

## Quarterly Restore Test Calendar (Per Client)

| Month | Test Type | Systems | Operator |
|-------|-----------|---------|----------|
| Q1 Jan | File + VM | Tier 0 VM + sample files | On-call tech A |
| Q1 Feb | SaaS Granular | M365: 1 mailbox, 1 SharePoint, 1 Teams | Backup admin |
| Q1 Mar | Offsite Access | Restore from immutable/offsite | Backup admin |
| Q2 Apr | File + VM | Tier 1 VM + sample files | On-call tech B |
| Q2 May | Database | SQL/PostgreSQL point-in-time | DBA/trained tech |
| Q2 Jun | Credential Recovery | Break-glass procedure | Manager + tech |
| Q3 Jul | File + VM | Tier 0 different VM | On-call tech C |
| Q3 Aug | SaaS Granular | Google Workspace / Salesforce | Backup admin |
| Q3 Sep | Application Stack | Multi-VM app (AD+SQL+Web) | Team drill |
| Q4 Oct | File + VM | Tier 2 VM | On-call tech A |
| Q4 Nov | Bare Metal | Physical server (if applicable) | Senior tech |
| Dec | Credential Recovery | Annual full break-glass | Manager + tech |

**Rotate operators. Never let the same person test their own backups.**

---

## Automation vs. Manual Drills

| Aspect | Automated (SureBackup/DataLabs/CI) | Manual (On-Call Drill) |
|--------|-------------------------------------|------------------------|
| Frequency | Nightly/weekly | Quarterly |
| Scope | Synthetic, representative | Real, varied, unpredictable |
| Validates | Mechanics, scripts, basic boot | Human process, pressure, docs, access |
| Evidence | Logs, screenshots (auto) | Full artifact package |
| Finds | Script bugs, config drift | Runbook gaps, credential issues, dependency surprises |
| Replaces | **Nothing** | **Nothing** |

**Run both. They catch different things.**

---

## Common Restore Test Failures (And What They Mean)

| Symptom | Root Cause | Fix |
|---------|------------|-----|
| VM boots but app fails | App depends on external service not restored | Dependency mapping, restore order |
| Database restores but inconsistent | Transaction logs not backed up / VSS failed | Log backup config, VSS writer validation |
| Permissions wrong | ACLs not captured / restore as different user | Backup with proper credentials, test restore as target user |
| Network unreachable | Static IPs, hardcoded DNS, firewall rules | DHCP in DR, DNS automation, infra-as-code |
| Certificates expired/invalid | Certs not backed up / auto-renewal broken | Cert backup, monitoring, automation |
| Licensing fails | Hardware ID change, license server unreachable | License portability plan, offline activation |
| SaaS item not found | Retention policy gap, backup job excluded folder | SaaS backup config audit, coverage report |
| Offsite restore times out | Bandwidth throttle, wrong endpoint, creds expired | Network test, credential rotation, monitoring |
| Break-glass fails | Password expired, MFA device lost, doc outdated | Quarterly drill, password manager, doc update |

---

## Evidence Package (Deliverable to Client)

Every restore test produces an evidence package:

```
/client-evidence/restore-tests/
├── 2026-Q1/
│   ├── 2026-01-15_tier0-vm-restore/
│   │   ├── test-plan.md
│   │   ├── execution-log.md
│   │   ├── screenshots/
│   │   ├── video.mp4
│   │   ├── hash-verification.txt
│   │   └── signoff.pdf
│   ├── 2026-02-10_saas-m365-restore/
│   │   └── ...
│   └── quarterly-summary.md
```

**Quarterly Summary** includes:
- Tests passed/failed/partial
- RTO achieved vs claimed
- Open remediation items with owners/dates
- Trend: improving/stable/declining
- Client risk acceptance signature (for known gaps)

---

## MSP-Specific: Multi-Tenant Restore Testing

| Challenge | Approach |
|-----------|----------|
| Shared backup infrastructure | Dedicated test networks per client; no cross-contamination |
| Client refuses to fund test time | Include 2 hrs/qtr in managed backup tier; bill overage |
| Client won't allow test restores | Document refusal in risk register; get written sign-off |
| Technician doesn't know client app | Client provides "health check" script/URL; run post-restore |
| SaaS backup per-client licenses | Test one user per client per quarter; rotate |

---

## Metrics That Matter

| Metric | Target | Warning | Critical |
|--------|--------|---------|----------|
| Restore test pass rate (all tiers) | 100% | < 90% | < 75% |
| Tier 0 RTO achieved | 100% of tests | Any miss | Pattern of misses |
| Evidence package completeness | 100% | Missing artifacts | No evidence |
| Operator rotation | 3+ unique techs/year | Same tech 2 quarters | Single tech only |
| Break-glass drill success | 100% | Any failure | Not tested |
| SaaS granular restore success | 100% | < 90% | Not tested |
| Remediation closure (from failures) | < 30 days | 30-60 days | > 60 days |

---

## Runbook Integration

Each restore test validates a runbook. If the runbook fails, **update the runbook immediately**.

```
RESTORE RUNBOOK STRUCTURE
─────────────────────────
1. Prerequisites (access, networks, tools, creds)
2. Step-by-step (numbered, imperative, screenshots)
3. Decision points (if X, do Y; if Z, escalate)
4. Validation checks (commands, URLs, hashes)
5. Rollback/abort criteria
6. Post-restore actions (DNS, certs, monitoring, user comms)
7. Evidence collection checklist
8. Owner / last validated / next review
```

Store runbooks in version control (Git). Link from backup job config. Review quarterly.

---

*Reference: Restore Testing Guide | Chiron | Backup Advisor Skill | August 2026*
*Model: nvidia/nemotron-3-ultra-550b-a55b:free | Provider: openrouter | Type: Reference Guide*