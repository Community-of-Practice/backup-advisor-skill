# Backup Advisor — MSP Community of Practice Skill

> **AI-assisted review tool that helps MSPs identify risk areas in backup strategies.**
> **Does not certify backups or create false confidence.**
> **Behaves like an experienced data protection advisor:** *"What assumptions are we making, and what should we verify?"*

---

## Overview

The **Backup Advisor** skill provides frameworks, templates, and decision tools for MSP practitioners to evaluate backup strategies through the lens of *validated recoverability* — not backup job completion rates.

Created for the **MSP Community of Practice Session 1: "When Good Backups Go Bad"** (August 2026), backed by Blumira and Twingate.

### Core Philosophy

| Traditional Approach | Backup Advisor Approach |
|---------------------|------------------------|
| Checklists & compliance | Questions & assumption-testing |
| "Backup completed successfully" | "Last restore test: 2026-07-15, 47 min, RTO met" |
| Vendor defaults trusted | Every default reviewed against RTO/RPO |
| Annual fire drill | Quarterly rotated-operator cold restores |
| Single credential plane | Isolated auth domain + break-glass + physical MFA |
| SaaS = "vendor handles it" | SaaS backup as first-class citizen with granular testing |

---

## Quick Start

```bash
# Load the skill in Hermes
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

# Deploy templates for a client engagement
cp templates/backup-reality-check-worksheet.md ./client-backup-review/
cp templates/backup-confidence-review.md ./client-backup-review/
cp templates/restore-test-runbook.md ./client-runbooks/
cp templates/backup-responsibility-matrix.md ./client-docs/

# Load the Vault agent profile for AI-assisted review
# (requires Hermes with SOUL-backup-advisor.md loaded)
```

---

## Skill Structure

```
backup-advisor/
├── SKILL.md                           # This skill definition
├── references/                        # Deep-dive reference guides
│   ├── backup-reality-check.md        # Assumption vs. Reality map, maturity model
│   ├── restore-testing-guide.md       # Test taxonomy, calendar, evidence standards
│   ├── ransomware-backup-architecture.md  # Credential isolation, immutable storage, key mgmt
│   ├── saas-backup-gaps.md            # M365, Google, Salesforce, Atlassian, GitHub coverage maps
│   ├── compliance-mapping.md          # SOC2, HIPAA, PCI, GDPR, NIST, CMMC evidence
│   └── backup-advisor-ai-prompt.md    # Vault system prompt, analysis framework, modules
├── templates/                         # Client-facing deliverables
│   ├── backup-reality-check-worksheet.md    # Workshop: Know / Assume / Validate + Risk Register
│   ├── backup-confidence-review.md          # QBR: Strengths / Questions / Risks / Next Steps
│   ├── restore-test-runbook.md              # Standardized test runbook with evidence checklist
│   └── backup-responsibility-matrix.md      # RACI for all backup activities
└── decision-tools/                    # Structured frameworks
    ├── backup-tier-classifier.md           # Business-impact tiering (0-4)
    ├── rto-rpo-reality-check.md            # Claimed vs. validated objectives
    ├── vendor-lockin-assessment.md         # 8-factor portability scoring + exit plan
    └── restore-test-planner.md             # Quarterly planner, operator rotation, coverage map
```

---

## Session 1 Assets

| Asset | Session Segment | Purpose |
|-------|-----------------|---------|
| **Backup Reality Check Worksheet** | Segment 1 | Fillable worksheet exposing "What We Know / Assume / Must Validate" |
| **Backup Confidence Review** | Segment 3 | Structured QBR output: Strengths, Questions, Risks, Next Steps |
| **Vault Agent Profile** (SOUL-backup-advisor.md) | Live Demo | AI-assisted review: paste strategy → get structured analysis |

### Facilitator Notes
- Load `SOUL-backup-advisor.md` as agent profile for live "Vault" demo
- Distribute `backup-reality-check-worksheet.md` during Segment 1 roundtable
- Use `backup-tier-classifier.md` during Segment 3 "Backup Plan Review"
- Reference `ransomware-backup-architecture.md` for Blumira/Twingate integration points

---

## The Vault Agent Profile

**Name:** Vault  
**Role:** Backup Advisor — veteran data protection practitioner

> *"You don't sell backup software; you expose the assumptions that turn incidents into disasters."*

### Specialized Analysis Modules
- **Ransomware Resilience Check** — credential isolation, air gaps, key management, canary detection
- **SaaS Coverage Audit** — Teams structure, Planner, Salesforce metadata, GitHub PRs/Issues
- **Credential Architecture Review** — separate auth domain, break-glass, physical MFA, API token hygiene
- **Vendor Lock-in Assessment** — data format portability, restore targets, contractual egress, exit planning

### Output Format (Matches Backup Confidence Review Template)
```
STRENGTHS IDENTIFIED          → Evidence-backed positives
QUESTIONS TO VALIDATE         → Confidence > evidence gaps with specific tests
POTENTIAL RISKS               → Unvalidated assumptions with impact/likelihood
RECOMMENDED NEXT STEPS        → Prioritized (P0/P1/P2), owned, dated, measurable
```

---

## Decision Tools in Practice

### Backup Tier Classifier
Classifies systems by **business impact**, not technology:
- **Tier 0 (Existential):** <1 hr RTO, <15 min RPO — AD, DNS, PKI, Core DB, ERP, License servers
- **Tier 1 (Critical):** <4 hr RTO, <1 hr RPO — App servers, Email, File shares, CRM
- **Tier 2 (Important):** <24 hr RTO, <4 hr RPO — Dev/Test, BI, Monitoring
- **Tier 3 (Standard):** <72 hr RTO, <24 hr RPO — Workstations, Archives
- **Tier 4 (Archive):** Days/Weeks — Compliance, Cold storage

### RTO/RPO Reality Check
Exposes the gap between documented and validated objectives:
| Claimed | Validated | Gap |
|---------|-----------|-----|
| "4-hour RTO" | Never tested at production scale | Unknown — likely 8-24 hrs |
| "1-hour RPO" | Hourly incrementals, VSS fails silently | Actual RPO: 24+ hrs |

### Vendor Lock-in Assessment
8-factor scoring (Data Format, Restore Portability, API, Contractual, Skills, Metadata, Catalog, Encryption Keys).  
**Score ≥ 16 = Exit Plan Required.**

### Restore Test Planner
Enforces:
- Tier 0: Weekly (rotated operator)
- Tier 1: Monthly (rotated operator)
- SaaS: Monthly granular
- Offsite/Immutable: Quarterly
- Credential Recovery: Quarterly
- **No tester repeats same system twice/year**

---

## Compliance Mapping

Maps backup-specific evidence to frameworks:

| Framework | Key Backup Controls |
|-----------|---------------------|
| **SOC 2 Type II** | CC6.1, CC6.7, CC7.2, A1.2 — restore logs, access controls, encryption, retention |
| **HIPAA** | §164.308(a)(7), §164.310(d), §164.312(a)(2) — contingency plan, backup plan, encryption |
| **PCI-DSS v4.0** | Req 3, 7, 10, 12 — CHD encryption, key mgmt, access control, audit trails, IR playbook |
| **GDPR** | Art 25, 32, 28(3) — DPIA, DPA chain, restore capability, erasure procedure |
| **NIST 800-53** | CP-6/9/10, SC-28 — test restores, offsite, separate storage, FIPS encryption |
| **CMMC 2.0 L2** | CP.L2-3.8.9, SC.L2-3.13.11 — CUI backup protection, integrity verification |

---

## Future Automation (Documented Concepts)

The following script concepts are captured for potential future development. The current skill remains advisory/educational.

| Concept | Purpose |
|---------|---------|
| `backup-audit.sh` | Read Veeam/Commvault/Restic configs → JSON reports (targets, retention, schedules) |
| `restore-test-runner.py` | Orchestrate restore tests via APIs → timing, validation, JUnit XML + markdown |
| `credential-audit.sh` | Check domain admin overlap, MFA status, password age, vault storage, break-glass |

> **Note**: Automation would extend the skill into operational tooling requiring security review before distribution.

---

## License

**CC-BY-SA 4.0** — Share freely, attribute, adapt for your practice.

All templates, frameworks, and reference guides are designed to be copied, modified, and integrated into your MSP practice.

---

## Attribution

**Author:** Chiron (Matt) — 25+ years net/sysadmin/MSP/homelab  
**Session:** MSP Community of Practice Session 1 — "When Good Backups Go Bad"  
**Date:** August 2026  
**Partners:** Blumira, Twingate  
**Model:** nvidia/nemotron-3-ultra-550b-a55b:free via OpenRouter

---

## Related Skills

- [`twingate-advisor`](../twingate-advisor) — ZTNA architecture, deployment, policy design for MSPs
- [`threat-intel-msp-briefing`](../threat-intel-msp-briefing) — Threat intelligence briefing generation
- [`lan-documentation`](../lan-documentation) — Automated LAN discovery and documentation

---

## Contributing

This skill was developed for a specific Community of Practice session. If you adapt it for your practice:

1. Fork the templates/frameworks
2. Add your own "assumptions that failed" stories to `references/backup-reality-check.md`
3. Update vendor references in `references/saas-backup-gaps.md` quarterly
4. Share improvements back to the community

---

*Backup Advisor Skill v0.1 | MSP Community of Practice | August 2026*