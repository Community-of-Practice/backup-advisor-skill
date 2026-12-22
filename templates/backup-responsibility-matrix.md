# Backup Responsibility Matrix (RACI)

> **Purpose**: Define and document who is Responsible, Accountable, Consulted, and Informed for every backup-related activity.
>
> **Usage**: Complete during onboarding, review quarterly, sign off annually. Prevents "I thought you were doing that" failures.

---

## RACI Definitions

| Code | Role | Meaning |
|------|------|---------|
| **R** | Responsible | Does the work to complete the activity |
| **A** | Accountable | Owns the outcome, approves the work, **only one A per activity** |
| **C** | Consulted | Provides input before/during (two-way communication) |
| **I** | Informed | Notified after completion (one-way communication) |

---

## Backup Responsibility Matrix

| Activity | MSP Backup Admin | MSP vCIO / Account Lead | MSP Security / Compliance | Client IT Lead / Admin | Client Exec Sponsor | Backup Vendor Support | Notes |
|----------|------------------|-------------------------|---------------------------|------------------------|---------------------|----------------------|-------|
| **STRATEGY & GOVERNANCE** | | | | | | | |
| Define backup scope & tier classification | R | A | C | C | I | I | Workshop annually |
| Define RTO/RPO per tier | C | A | C | R | I | I | Client owns business requirements |
| Approve backup budget & storage costs | I | R | C | C | A | I | QBR discussion |
| Select backup platform(s) & cloud targets | R | A | C | C | I | C | Vendor eval includes exit plan |
| Define retention policies | R | A | C | C | I | I | Compliance-driven |
| Document & maintain risk register | R | A | C | C | I | I | Review quarterly |
| Client sign-off on residual risk | I | R | C | C | A | I | Annual + material changes |
| **CONFIGURATION & OPERATIONS** | | | | | | | |
| Configure backup jobs & schedules | R | I | C | C | I | C | Change-controlled |
| Add/remove systems from protection | R | I | I | C | I | I | Automated discovery preferred |
| Monitor daily backup health | R | I | I | I | I | I | Alerting to MSP NOC |
| Respond to backup failures | R | I | I | I | I | C | SLA: < 4 hrs business, < 24 hrs all |
| Manage backup storage capacity | R | A | I | I | I | I | Forecast quarterly |
| Manage backup software updates/patches | R | I | C | I | I | C | Test in lab first |
| Manage cloud storage lifecycle (tiering, deletion) | R | A | C | I | I | I | Cost optimization |
| **CREDENTIALS & ACCESS** | | | | | | | |
| Provision backup admin accounts | R | A | C | I | I | I | Separate identity plane |
| Enforce MFA on backup consoles | R | A | R | I | I | I | No exceptions |
| Manage break-glass / emergency credentials | R | A | R | I | I | I | Physical tokens, dual control, quarterly test |
| Rotate API tokens / service account passwords | R | I | C | I | I | I | 90-day rotation |
| Audit backup admin access (quarterly) | C | A | R | C | I | I | Remove stale, verify least privilege |
| Credential recovery procedure (IdP down) | R | A | R | C | I | I | Documented, tested, physical |
| **RESTORE & VALIDATION** | | | | | | | |
| Author restore runbooks | R | A | C | C | I | C | Version-controlled |
| Execute scheduled restore tests | R | I | I | C | I | C | Rotated operators |
| Validate restore test results | R | A | C | C | I | I | Evidence package |
| Execute emergency restore (incident) | R | A | C | C | I | C | Incident commander = A |
| Coordinate multi-system recovery order | R | A | C | R | I | I | Dependency map driven |
| Post-incident restore review | C | A | R | R | I | C | Root cause, improvements |
| **SAAS BACKUP** | | | | | | | |
| Configure SaaS backup coverage | R | I | C | C | I | C | Per platform gaps |
| Monitor SaaS backup health | R | I | I | I | I | I | Separate console |
| Test SaaS granular restores | R | I | I | C | I | C | Monthly per platform |
| Evaluate new SaaS platform coverage | R | I | C | C | I | C | Quarterly review |
| **COMPLIANCE & REPORTING** | | | | | | | |
| Generate monthly backup health report | R | I | I | I | I | I | Automated + narrative |
| Generate quarterly confidence review | C | A | C | C | I | I | QBR deliverable |
| Collect compliance evidence (SOC2, HIPAA, etc.) | R | A | R | C | I | C | Per framework reqs |
| Respond to audit requests | C | A | R | C | I | C | Timely, complete |
| Maintain vendor DPA/BAA status | I | A | R | I | I | R | Track expirations |
| **DISASTER RECOVERY INTEGRATION** | | | | | | | |
| Define DR trigger criteria | C | A | C | R | A | I | Client declares disaster |
| Execute DR failover (backup as source) | R | A | C | C | I | C | Runbook driven |
| Validate DR site readiness | R | A | C | C | I | I | Quarterly |
| Coordinate DNS/cert/network cutover | R | A | C | R | I | I | Pre-staged where possible |
| **VENDOR MANAGEMENT** | | | | | | | |
| Manage backup vendor relationship | I | R | I | I | I | A | Contract, renewal, escalation |
| Track vendor roadmap & EOL | R | I | I | I | I | C | Annual review |
| Evaluate vendor lock-in & exit strategy | R | A | C | C | I | I | Costed migration plan |
| Coordinate vendor support escalations | R | I | I | I | I | A | Severity-based SLA |

---

## Client-Specific Overrides

> Document any deviations from standard matrix for this client.

| Activity | Override | Reason | Approved By | Date |
|----------|----------|--------|-------------|------|
| | | | | |
| | | | | |
| | | | | |

---

## Sign-Off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| MSP vCIO / Account Lead | | | |
| MSP Backup Admin Lead | | | |
| MSP Security / Compliance Lead | | | |
| Client IT Lead / Admin | | | |
| Client Exec Sponsor | | | |

**Review Cycle**: Quarterly (operations), Annually (strategy/governance), On material change

---

## Quick-Start: Minimum Viable RACI (For New Engagements)

If full matrix is too heavy initially, start with these 5 critical assignments:

| Critical Activity | Accountable (A) | Responsible (R) |
|-------------------|-----------------|-----------------|
| Backup scope covers all Tier 0-1 systems | Client Exec Sponsor | MSP Backup Admin |
| RTO/RPO defined and signed off | Client Exec Sponsor | MSP vCIO |
| Restore tests executed quarterly | MSP vCIO | MSP Backup Admin (rotated) |
| Break-glass credentials tested quarterly | MSP Security Lead | MSP Backup Admin |
| Risk register reviewed & signed quarterly | MSP vCIO | Client Exec Sponsor |

---

*Template: Backup Responsibility Matrix v1.0 | Chiron | Backup Advisor Skill | August 2026*
*Model: nvidia/nemotron-3-ultra-550b-a55b:free | Provider: openrouter | Type: Governance Template*
*License: CC-BY-SA 4.0 — Share freely, attribute, adapt for your practice*