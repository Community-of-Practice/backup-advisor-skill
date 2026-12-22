---
name: backup-advisor
description: Backup Advisor for MSPs — AI-assisted review tool that identifies risk areas in backup strategies. Does not certify backups or create false confidence. Behaves like an experienced data protection advisor: "What assumptions are we making, and what should we verify?"
version: 0.1.0
author: Chiron
tags:
  - backup
  - disaster-recovery
  - msp
  - data-protection
  - ransomware
  - compliance
  - education
related_skills:
  - twingate-advisor
  - threat-intel-msp-briefing
  - lan-documentation
---

# Backup Advisor Skill

> **Status**: Draft v0.1 — Core framework for MSP Community of Practice Session 1: "When Good Backups Go Bad"
>
> **Audience**: MSP practitioners, vCIOs, solutions architects, backup operators
>
> **Philosophy**: Questions over checklists. Assumptions over compliance. Validation over certification. The goal is not a "backup score" — it's better questions.

---

## 1. Quick Start

```bash
# Load the skill
skill load backup-advisor

# Browse references
cat references/backup-reality-check.md
cat references/restore-testing-guide.md
cat references/ransomware-backup-architecture.md
cat references/saas-backup-gaps.md
cat references/compliance-mapping.md
cat references/backup-advisor-ai-prompt.md

# Use decision tools
cat decision-tools/backup-tier-classifier.md
cat decision-tools/rto-rpo-reality-check.md
cat decision-tools/vendor-lockin-assessment.md
cat decision-tools/restore-test-planner.md

# Deploy templates
cp templates/backup-reality-check-worksheet.md ./client-backup-review/
cp templates/backup-confidence-review.md ./client-backup-review/
cp templates/restore-test-runbook.md ./client-runbooks/
cp templates/backup-responsibility-matrix.md ./client-docs/
```

---

## 2. Reference Guides

### 2.1 Backup Reality Check
**File**: `references/backup-reality-check.md`

Core reference for Session 1. Maps the gap between "backup completed successfully" and "we can recover."

| Assumption | Reality Check | Validation Method |
|------------|---------------|-------------------|
| "Backup completed successfully" | Job success ≠ recoverable data | Restore test (file, VM, DB, bare metal) |
| "Immutable means untouchable" | Immutable storage ≠ immutable access paths | Test admin credential compromise scenario |
| "Client knows what matters" | Clients often miss critical systems | Dependency mapping workshop |
| "Documentation is current docs = current reality | Docs rot faster than infra changes | Quarterly doc-vs-reality audit |
| "Restore works under pressure" | Untested restores fail under stress | Quarterly timed restore drills |
| "Vendor defaults are enough" | Defaults optimize for backup success, not recovery | Review every default against RTO/RPO |

**Key Insight**: The backup job is the *easy part*. The restore — under pressure, with missing credentials, on unfamiliar hardware, with a compromised admin account — is where strategies fail.

---

### 2.2 Restore Testing Guide
**File**: `references/restore-testing-guide.md`

| Test Type | Frequency | Scope | Success Criteria |
|-----------|-----------|-------|------------------|
| Single file restore | Monthly | Random file, random age | < 5 min, correct version, permissions intact |
| Full VM restore | Quarterly | Critical VM (DC, SQL, ERP) | < RTO, boots, services start, data consistent |
| Database point-in-time | Monthly | Production DB | < RPO, transactionally consistent, app connects |
| Bare metal restore | Semi-annual | Physical server / workstation | Boots, drivers load, domain join, apps run |
| SaaS item restore | Monthly | M365 mailbox/SharePoint/OneDrive | Item recovered, permissions correct, user access |
| Offsite/air-gap restore | Quarterly | Offsite copy / immutable bucket | Accessible without primary infra, decrypts, restores |
| Full DR failover | Annual | Entire critical tier | RTO met, dependencies resolved, users productive |

**Automation**: Use Veeam SureBackup, DataLabs, or scripted restores to CI/CD pipelines. **But**: Manual test by on-call tech quarterly — automation hides bus-factor problems.

---

### 2.3 Ransomware Backup Architecture
**File**: `references/ransomware-backup-architecture.md`

**Threat Model**: Attacker has domain admin, backup admin, and physical/virtual access to backup infrastructure.

| Layer | Control | Validation |
|-------|---------|------------|
| **Credential Isolation** | Backup admin accounts separate from domain admin; no shared creds | Credential audit; attack path simulation |
| **Immutable Storage** | S3 Object Lock / Wasabi / Backblaze B2 / Azure Immutable Blob / On-prem (TrueNAS/MinIO with WORM) | Attempt delete/modify via compromised admin creds — must fail |
| **Air Gap (Logical/Physical)** | Offline tape, removable disk, or network-segmented vault with separate auth | Restore from air-gap without primary network |
| **Encryption Key Management** | Keys not stored on backup server; HSM or split knowledge | Simulate backup server compromise — keys unavailable |
| **Monitoring & Alerting** | Backup deletion attempts, mass encryption detection, anomalous access | SIEM rules tested quarterly |
| **Recovery Priority Matrix** | Pre-defined: AD → DNS → DB → App → File → Archive | Tabletop exercise validates order |

**Critical Insight**: Immutable storage with compromised admin creds = mutable storage. The *access path* to immutability must be independently secured.

---

### 2.4 SaaS Backup Gaps
**File**: `references/saas-backup-gaps.md`

| Platform | Common Gap | Validation Question |
|----------|------------|---------------------|
| **M365 Exchange** | Deleted items retention ≠ backup; no point-in-time for mailbox | Can you restore a mailbox to 14 days ago, minus 3 deleted emails? |
| **M365 SharePoint/OneDrive** | Versioning ≠ backup; recycle bin 93 days max | Can you restore a site collection deleted 100 days ago? |
| **M365 Teams** | Chat/channel data complex; third-party required for full fidelity | Can you restore a private channel with tabs, files, chat history? |
| **Google Workspace** | Vault ≠ backup; export limits; no granular restore | Can you restore one user's Drive from 6 months ago without domain-wide restore? |
| **Salesforce** | Weekly export ≠ backup; metadata/data separation; API limits | Can you restore a custom object's data + metadata from 30 days ago? |
| **GitHub/GitLab** | Git history ≠ backup; issues, PRs, Actions, Pages not in git clone | Can you restore a repo with all issues, PRs, and Actions secrets? |

**MSP Pattern**: Most MSPs back up servers but not SaaS. SaaS is now the primary data store for many clients.

---

### 2.5 Compliance Mapping
**File**: `references/compliance-mapping.md`

### 2.6 Backup Advisor AI Prompt
**File**: `references/backup-advisor-ai-prompt.md`

The AI prompt/logic that powers the Backup Advisor assistant (Vault). Defines the analytical framework, specialized modules (ransomware, SaaS, credentials, vendor lock-in), and output format matching the Backup Confidence Review template.

| Framework | Key Controls | Backup Evidence Required |
|-----------|--------------|--------------------------|
| **SOC 2 Type II** | CC6.1, CC6.7, CC7.2, A1.2 | Restore test logs, access controls, encryption proof, retention records |
| **HIPAA** | §164.308(a)(7), §164.310(d), §164.312(a)(2) | Contingency plan, data backup plan, encryption, access logs |
| **PCI-DSS** | Req 3, 7, 10, 12 | Encrypted backups, access control, audit trails, tested recovery |
| **GDPR** | Art 25, 32, 28(3) | Data protection by design, security of processing, processor agreements |
| **NIST 800-53** | CP-6, CP-9, CP-10, SC-28 | Backup storage, info system recovery, integrity, protection at rest |
| **CMMC 2.0** | L2: CP.L2-3.8.9, SC.L2-3.13.11 | Backup protection, CUI protection at rest |

**Template**: `templates/compliance-evidence-checklist.md` — maps each control to specific backup artifacts.

---

## 3. Templates

### 3.1 Backup Reality Check Worksheet
**File**: `templates/backup-reality-check-worksheet.md`

Fillable worksheet for client workshops. Not a checklist — a *question generator*.

Sections:
- **What We Know** (documented, verified)
- **What We Assume** (undocumented, untested)
- **What We Must Validate** (specific tests, owners, deadlines)
- **Risk Register** (assumption → impact → likelihood → validation → owner)

### 3.2 Backup Confidence Review
**File**: `templates/backup-confidence-review.md`

Structured review for quarterly business reviews (QBRs) or pre-engagement assessments.

Output: **Strengths**, **Questions to Validate**, **Potential Risks**, **Recommended Next Steps** — formatted for client-facing delivery.

### 3.3 Restore Test Runbook
**File**: `templates/restore-test-runbook.md`

Step-by-step runbook for each restore test type. Includes:
- Prerequisites (access, credentials, target environment)
- Steps (numbered, with expected duration)
- Success criteria (measurable)
- Rollback/cleanup
- Results template (date, tester, duration, issues, evidence)

### 3.4 Backup Responsibility Matrix (RACI)
**File**: `templates/backup-responsibility-matrix.md`

| Activity | MSP Backup Admin | MSP vCIO | Client IT Lead | Client Exec Sponsor | Backup Vendor |
|----------|------------------|----------|----------------|---------------------|---------------|
| Define RTO/RPO | C | A | R | I | I |
| Select backup targets | R | A | C | I | C |
| Configure jobs | R | I | C | I | C |
| Monitor daily | R | I | I | I | I |
| Run restore tests | R | A | C | I | C |
| Approve BOM/costs | C | R | C | A | I |
| Declare disaster | I | C | R | A | I |
| Execute recovery | R | A | C | I | C |
| Post-incident review | R | A | R | A | C |

---

## 4. Decision Tools

### 4.1 Backup Tier Classifier
**File**: `decision-tools/backup-tier-classifier.md`

Classifies systems into tiers based on business impact, not technology.

| Tier | RTO | RPO | Examples | Backup Method | Test Frequency |
|------|-----|-----|----------|---------------|----------------|
| **Tier 0: Existential** | < 1 hr | < 15 min | AD, DNS, PKI, Core DB, ERP | Continuous replication + immutable snapshots | Weekly |
| **Tier 1: Critical** | < 4 hr | < 1 hr | App servers, CRM, Email, File shares | Hourly incremental + daily full + immutable offsite | Monthly |
| **Tier 2: Important** | < 24 hr | < 4 hr | Dev/test, secondary apps, non-prod DB | Daily incremental + weekly full + offsite | Quarterly |
| **Tier 3: Standard** | < 72 hr | < 24 hr | Workstations, archives, logs | Daily/weekly + offsite | Semi-annual |
| **Tier 4: Archive** | Days/Weeks | Days | Compliance archives, cold storage | Immutable object lock, tape | Annual spot check |

**Usage**: Walk client through each system. Ask: "If this is gone for 4 hours, what breaks? 24 hours? A week?"

---

### 4.2 RTO/RPO Reality Check
**File**: `decision-tools/rto-rpo-reality-check.md`

| Claimed RTO | Claimed RPO | Questions to Validate |
|-------------|-------------|----------------------|
| 1 hour | 15 min | Last full VM restore: when? Duration? Dependencies? Credentials available? |
| 4 hours | 1 hour | Tested with production data volume? Network bandwidth verified? |
| 24 hours | 4 hours | Offsite restore tested? Bandwidth from cloud/offsite? |
| "ASAP" | "Minimal" | **Red flag** — undefined = untestable |

**Output**: Gap report showing Claimed vs. Validated RTO/RPO per tier.

---

### 4.3 Vendor Lock-in Assessment
**File**: `decision-tools/vendor-lockin-assessment.md`

| Factor | Low Risk | Medium Risk | High Risk |
|--------|----------|-------------|-----------|
| **Data Format** | Open (VMDK, RAW, SQL dump, .eml) | Proprietary but documented | Proprietary, undocumented, encrypted with vendor key |
| **Restore Portability** | Restore to any hypervisor/cloud | Restore to limited targets | Restore only to vendor appliance/cloud |
| **API/Automation** | Full REST API, Terraform provider | Limited CLI/API | GUI only |
| **Contractual** | Month-to-month, data egress free | Annual, reasonable egress | Multi-year, high egress fees, data hostage clauses |
| **Skill Availability** | Wide talent pool (Veeam, Veeam, Restic) | Niche vendor certs | Single vendor, few certified techs |

**Action**: Score each backup platform. High risk = exit plan required.

---

### 4.4 Restore Test Planner
**File**: `decision-tools/restore-test-planner.md`

Quarterly planner template:

| Quarter | Week | Test Type | System | Tester | Evidence Required | Status |
|---------|------|-----------|--------|--------|-------------------|--------|
| Q1 | 2 | Single file | File server (random) | Tech A | Screenshot, hash match | ☐ |
| Q1 | 6 | Full VM | SQL Server (Tier 0) | Tech B | Video, boot log, app connect | ☐ |
| Q1 | 10 | SaaS item | M365 mailbox | Tech C | Restored item screenshot | ☐ |
| Q2 | 2 | Bare metal | DC physical | Tech A | Boot photo, dcdiag | ☐ |
| ... | ... | ... | ... | ... | ... | ... |

**Rule**: No tester repeats the same system twice in a year. Rotates bus factor.

---

## 5. Future Automation Ideas (Documented for Later)

> **Note**: These script concepts are documented for potential future development. The current Backup Advisor skill is advisory/educational — it provides frameworks, templates, and decision tools. Automation scripts would extend the skill into operational tooling and require careful security review before distribution.

### 5.1 backup-audit.sh (Concept)
```bash
#!/bin/bash
# Backup configuration auditor — reads Veeam/Commvault/Restic/etc configs
# Outputs: backup-targets.json, retention-policies.json, schedule-report.json
# Usage: ./backup-audit.sh --platform veeam --config /path/to/config
```

### 5.2 restore-test-runner.py (Concept)
```python
#!/usr/bin/env python3
# Orchestrates restore tests, captures timing, validates results
# Integrates with Veeam API, Restic, Rclone, cloud provider APIs
# Outputs: JUnit XML for CI/CD, markdown for runbooks
```

### 5.3 credential-audit.sh (Concept)
```bash
#!/bin/bash
# Audits backup admin credential hygiene
# Checks: domain admin overlap, MFA status, password age, vault storage, break-glass accounts
```

---

## 6. Session 1 Integration

This skill is designed to support **Community of Practice Session 1: "When Good Backups Go Bad" (August 2026)**.

### Assets Delivered for Session:
1. **Backup Reality Check Worksheet** — fillable during Segment 1
2. **Backup Confidence Review** — used in Segment 3 "Backup Plan Review"
3. **Backup Advisor AI Assistant** — this skill, loaded as agent profile for live demo

### Facilitator Notes:
- Load `SOUL-backup-advisor.md` as agent profile for live AI-assisted review demo
- Use `decision-tools/backup-tier-classifier.md` during Segment 3 discussion
- Distribute `templates/backup-reality-check-worksheet.md` as take-home asset
- Reference `references/ransomware-backup-architecture.md` for Blumira/Twingate integration points

---

## 7. Maintenance

- **Quarterly**: Update vendor references, compliance mappings, SaaS gaps
- **Per Session**: Add new "assumptions that failed" from community stories
- **Annually**: Review tier classifier against evolving threat landscape
- **On Demand**: Patch when vendor APIs change (Veeam, cloud providers, SaaS)

---

*Backup Advisor Skill v0.1 | Chiron | MSP Community of Practice | August 2026*