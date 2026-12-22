# Backup Confidence Review Template

> **Purpose**: Structured review for QBRs, pre-engagement assessments, or post-incident retrospectives.
> **Output**: Executive-ready summary: Strengths, Questions to Validate, Potential Risks, Recommended Next Steps.
> **Philosophy**: Not a "backup score." A mirror showing where confidence exceeds validation.

---

## Review Context

| Field | Value |
|-------|-------|
| Client | |
| Review Date | |
| Review Period | (e.g., Q3 2026, or "Post-incident 2026-07-15") |
| Review Type | [ ] Quarterly Business Review  [ ] Pre-Engagement Assessment  [ ] Post-Incident Retrospective  [ ] Compliance Audit Prep |
| Conducted By | |
| Participants | |
| Backup Platform(s) | |
| SaaS Backup Platform(s) | |

---

## Executive Summary (1 Paragraph)

> Write this last. 3-4 sentences: overall posture, top risk, key validation gap, primary recommendation.

---

## SECTION 1: Strengths Identified (Evidence-Based)

> Only include items with **current, verifiable evidence**. "We have immutable storage" → "Wasabi Object Lock enabled, verified delete attempt failed 2026-06-15."

| # | Strength | Evidence | Last Validated |
|---|----------|----------|----------------|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |

**Examples of Evidence-Backed Strengths:**
- Backups stored separately from production (offsite target configured, network diagram current)
- Retention policies documented and match compliance requirements (policy doc v2.3, client signed 2026-01)
- Restore procedures exist for all Tier 0-1 systems (runbooks in Git, v1.4, reviewed 2026-05)
- Credential isolation implemented (backup console on dedicated Entra ID tenant, no Domain Admin overlap)
- Quarterly restore tests executed and documented (last 4 quarters: 2026-Q1 through 2025-Q4)
- SaaS backup covers Exchange, SharePoint, OneDrive, Teams chat/channel (Veeam M365, coverage report current)

---

## SECTION 2: Questions to Validate (Confidence > Evidence)

> Areas where the team *believes* things work but lacks recent proof. Each question should map to a specific validation test.

| # | Question | Why It Matters | Suggested Validation Test | Owner | Target Date |
|---|----------|----------------|---------------------------|-------|-------------|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |
| 4 | | | | | |
| 5 | | | | | |
| 6 | | | | | |
| 7 | | | | | |
| 8 | | | | | |

**Standard Questions to Consider:**
- Can backup access be recovered if the identity provider (Entra ID / Okta / AD) is unavailable?
- When was the last successful **full VM restore** of a Tier 0 system by someone **other than the backup admin**?
- Are critical application dependencies (AD, DNS, certs, license servers) documented in restore order?
- Does the recovery plan include **business decisions** (notify insurer, engage legal, customer comms) or only technical steps?
- What would happen if the person responsible for backups was unavailable during an incident?
- When was the last **offsite/cloud restore test** without primary network/IdP access?
- Are encryption keys recoverable without the backup server?
- Does SaaS backup cover Teams structure, Planner, Forms, Power Platform, Salesforce metadata?
- Has a **credential compromise simulation** been run against immutable storage?
- Is the **vendor's default retention** sufficient for the client's actual RPO, or just the policy default?

---

## SECTION 3: Potential Risks (Validated Gaps)

> Items where evidence shows a gap, or where a reasonable threat scenario lacks mitigation. Each risk should have: **Scenario → Impact → Current State → Gap → Recommended Mitigation**.

| # | Risk Scenario | Impact (1-5) | Likelihood (1-5) | Risk Score | Current Mitigation | Gap | Recommended Mitigation | Owner | Target |
|---|---------------|--------------|------------------|------------|-------------------|-----|------------------------|-------|--------|
| 1 | | | | | | | | | |
| 2 | | | | | | | | | |
| 3 | | | | | | | | | |
| 4 | | | | | | | | | |
| 5 | | | | | | | | | |

**Risk Score = Impact × Likelihood** | **≥ 12 = Critical** | **8-11 = High** | **4-7 = Medium** | **< 4 = Low**

### Common Risk Patterns (Check All That Apply)

- [ ] **Immutable storage exists, but administrative access pathways may not be independent** (same IdP, same admin creds)
- [ ] **Recovery priorities are unclear or undocumented** (no dependency map, no tiered restore order)
- [ ] **Restore testing frequency does not match business expectations** (annual test, 4-hour RTO claim)
- [ ] **SaaS backup coverage gaps** (Teams structure, Planner, Salesforce metadata, GitHub PRs/Issues)
- [ ] **Single point of knowledge** (only one person knows restore process / encryption password / break-glass)
- [ ] **Documentation not validated this quarter** (runbook references decommissioned hosts, old creds)
- [ ] **Offsite restore untested without primary infrastructure** (cloud gateway, IdP, network dependencies)
- [ ] **Vendor lock-in high** (proprietary format, no API, high egress fees, multi-year contract)
- [ ] **Backup server itself not backed up / not in DR plan** (config, catalog, encryption keys)
- [ ] **Client has not signed off on residual risk** (risk register exists but no exec signature)

---

## SECTION 4: Recommended Next Steps (Prioritized, Actionable)

> Each step: **Action → Owner → Deadline → Evidence of Completion → Budget Impact**

| Priority | Action | Owner | Deadline | Evidence of Completion | Budget Impact |
|----------|--------|-------|----------|------------------------|---------------|
| P0 (Critical) | | | | | |
| P0 (Critical) | | | | | |
| P1 (High) | | | | | |
| P1 (High) | | | | | |
| P2 (Medium) | | | | | |
| P2 (Medium) | | | | | |
| P3 (Low) | | | | | |

### Standard Recommendations to Consider

| Area | Typical P0/P1 Actions |
|------|----------------------|
| **Credential Isolation** | Deploy dedicated Entra ID tenant / Okta org for backup console; enroll break-glass YubiKeys; test quarterly |
| **Restore Testing** | Schedule Tier 0 VM restore by rotated on-call tech next 30 days; document in evidence package |
| **Dependency Mapping** | Workshop with client: whiteboard AD→DNS→Certs→SQL→App; produce restore order doc |
| **SaaS Coverage** | Enable Veeam M365 Teams/Planner/Forms backup; test granular restore of Teams channel |
| **Immutable Storage Validation** | Pen test: attempt delete from locked bucket using compromised backup admin creds |
| **Offsite Restore Drill** | Restore 500 GB from Wasabi to DR site VLAN without primary network/IdP |
| **Key Management** | Migrate encryption keys to Cloud KMS / HSM; test key recovery without backup server |
| **Documentation** | Runbook archaeology exercise: follow runbook cold, fix gaps, version bump |
| **Client Risk Sign-off** | Present risk register at next QBR; get exec signature on accepted risks |

---

## SECTION 5: Tier Validation Summary (Claimed vs. Validated)

| Tier | System(s) | Claimed RTO | Validated RTO | Claimed RPO | Validated RPO | Last Test | Status |
|------|-----------|-------------|---------------|-------------|---------------|-----------|--------|
| 0 | | | | | | | |
| 1 | | | | | | | |
| 2 | | | | | | | |
| 3 | | | | | | | |
| 4 | | | | | | | |
| SaaS | | N/A | N/A | | | | |

**Status**: [ ] Validated  [ ] Partially Validated  [ ] Untested  [ ] Failed Validation

---

## SECTION 6: Client Decisions Required

> Items needing client executive decision (budget, risk acceptance, scope change).

| # | Decision Needed | Options | Recommendation | Client Owner | Due Date |
|---|----------------|---------|----------------|--------------|----------|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |

---

## Appendix: Evidence Index

| Artifact | Location | Last Updated | Reviewed By |
|----------|----------|--------------|-------------|
| Backup job configs (export) | | | |
| Retention policy doc | | | |
| Runbooks (Git repo) | | | |
| Restore test logs (last 4 quarters) | | | |
| Credential audit report | | | |
| Immutable storage verification | | | |
| SaaS coverage report | | | |
| Risk register | | | |
| Client risk sign-off | | | |
| Vendor contracts / DPAs / BAAs | | | |

---

## Sign-Off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| MSP Review Lead | | | |
| MSP vCIO / Account Lead | | | |
| Client IT Lead (acknowledge) | | | |
| Client Exec Sponsor (accept risks) | | | |

---

*Template: Backup Confidence Review v1.0 | Chiron | Backup Advisor Skill | August 2026*
*Model: nvidia/nemotron-3-ultra-550b-a55b:free | Provider: openrouter | Type: Assessment Template*
*License: CC-BY-SA 4.0 — Share freely, attribute, adapt for your practice*