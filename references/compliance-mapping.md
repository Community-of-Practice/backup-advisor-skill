# Compliance Mapping Reference

> **Purpose**: Map backup-specific evidence requirements to major compliance frameworks for MSP client deliverables.
>
> **Usage**: During QBRs, audit prep, and client onboarding to demonstrate backup program maturity.

---

## SOC 2 Type II (Trust Services Criteria)

| Criterion | Backup Requirement | Evidence Artifacts | Collection Frequency |
|-----------|-------------------|-------------------|---------------------|
| **CC6.1** Logical Access | Backup admin access controlled, least privilege, MFA | Access control list, MFA enforcement report, quarterly access review | Quarterly |
| **CC6.7** Data Transmission | Backup data encrypted in transit (TLS 1.2+) | Network diagram, TLS config screenshots, vulnerability scan | Annual + change |
| **CC7.2** System Monitoring | Backup job monitoring, alerting on failure, SLA tracking | Monitoring dashboard export, alert history, SLA report | Monthly |
| **CC8.1** Change Management | Backup config changes tracked, tested, approved | Change log, test results, approval records | Per change |
| **A1.2** Availability (Backup) | Backup schedules meet RPO, restore tested meets RTO | Backup schedule config, restore test logs, RTO/RPO validation | Quarterly |
| **PI1.1** Processing Integrity | Backup completeness verified (checksums, VSS, app-consistent) | VSS writer status, application-consistent logs, integrity checks | Per job |

**Key Insight**: SOC 2 auditors increasingly ask for *restore test evidence*, not just backup job logs.

---

## HIPAA (Security Rule)

| Standard | Implementation Spec | Backup Requirement | Evidence |
|----------|---------------------|-------------------|----------|
| **§164.308(a)(7)** Contingency Plan | Required | Documented DR plan with backup as foundation | DR plan document, tested annually |
| **§164.308(a)(7)(ii)(A)** Data Backup Plan | Required | Exact copy of ePHI, verified, offline/immutable copy | Backup config, retention policy, immutable storage proof |
| **§164.308(a)(7)(ii)(B)** Disaster Recovery Plan | Required | Procedures to restore ePHI, priority order, roles | DR runbook, restore test log, responsibility matrix |
| **§164.308(a)(7)(ii)(C)** Emergency Mode Operation | Required | Critical ePHI accessible during emergency | Failover test, Tier 0 restore validation |
| **§164.308(a)(7)(ii)(D)** Testing & Revision | Addressable | Periodic testing of backup/DR, revisions | Quarterly restore test log, post-test updates |
| **§164.310(d)(1)** Device & Media Controls | Required | PHI on backup media tracked, sanitized, encrypted | Media inventory, encryption verification, disposal log |
| **§164.312(a)(2)(iv)** Encryption | Addressable | ePHI encrypted at rest in backup | Encryption config, key management doc, KMS proof |
| **§164.312(b)** Audit Controls | Required | Backup access/alteration logged, reviewed | Audit log export, SIEM alerts, quarterly review |

**BAA Note**: If MSP handles ePHI backups, MSP *is* a Business Associate. BAA required with client. Backup vendor (Veeam, Wasabi, etc.) also needs BAA if they touch ePHI.

---

## PCI-DSS v4.0

| Requirement | Backup Implication | Evidence |
|-------------|-------------------|----------|
| **Req 3** Protect Stored CHD | Cardholder data in backups encrypted, keys managed | Encryption config, key custody, key rotation log |
| **Req 3.4** PAN Unreadable | PAN rendered unreadable in backup (encryption/tokenization) | Data masking proof, tokenization verification |
| **Req 3.5/3.6** Key Management | Backup encryption keys protected, rotated, split knowledge | KMS config, key ceremony log, HSM attestation |
| **Req 7** Restrict Access | Backup access limited to need-to-know | Access control matrix, quarterly review |
| **Req 8** Identify & Authenticate | MFA for backup console, unique IDs | MFA enforcement report, user list |
| **Req 10** Track & Monitor | All backup access logged, alerts on anomalies | SIEM rules, log retention (1 yr online, 3 yr total) |
| **Req 12.10** Incident Response | Backup compromise in IR plan | IR playbook section, tabletop exercise log |
| **Req 12.10.1** Backup Compromise | Specific procedure for backup encryption/deletion | Ransomware backup playbook, tested |

**SAQ Note**: Clients on SAQ A-EP, C, D need backup evidence. SAQ A (fully outsourced) may not.

---

## GDPR

| Article | Requirement | Backup Implication | Evidence |
|---------|-------------|-------------------|----------|
| **Art 25** Data Protection by Design | Backup minimization, pseudonymization | Backup excludes unnecessary PII, DPIA for backup | DPIA record, data mapping, exclusion rules |
| **Art 28(3)** Processor Contracts | Backup vendor as processor/sub-processor | DPA with backup SaaS, cloud storage, MSP | Signed DPAs, vendor inventory |
| **Art 32(1)(c)** Availability & Resilience | "Ability to restore availability and access... in timely manner" | Validated RTO, tested restores, offsite | Restore test log, RTO validation, DR test |
| **Art 32(1)(b)** Confidentiality | Backup encryption, access control | Encryption at rest/in transit, least privilege | Config screenshots, access review |
| **Art 33/34** Breach Notification | 72-hour notification if backup breached | Backup monitoring, breach detection | Alert config, IR plan, notification template |
| **Art 17** Right to Erasure | Must be able to delete from backups | Selective delete capability, or retention expiry | Deletion procedure, retention schedule |

**Key Tension**: Right to Erasure (Art 17) vs. Backup Retention. Solution: Document lawful basis for retention (Art 6), set retention limits, exclude from backup where possible, or use encryption + key destruction for "logical erasure."

---

## NIST 800-53 Rev. 5 (CMMC, FedRAMP Alignment)

| Control | Backup Requirement | Evidence |
|---------|-------------------|----------|
| **CP-6** Information System Backup | Backups at org-defined frequency, integrity verified, protected | Backup schedule, integrity check logs, protection config |
| **CP-6(1)** Test Restore | Test restores org-defined frequency, using representative data | Quarterly restore test logs, data representativeness doc |
| **CP-6(2)** Offsite Storage | Offsite backup storage, geographic separation | Offsite config, distance verification, cloud region map |
| **CP-6(3)** Separate Storage | Backup stored separately from operational system | Network diagram, separate accounts, immutability proof |
| **CP-9** Information System Backup | Redundant backup capability | Multiple targets, multiple methods (e.g., Veeam + Restic) |
| **CP-10** Information System Recovery & Reconstitution | Recovery procedures, priority order, validation | DR runbook, dependency map, validation checklist |
| **SC-28(1)** Protection of Information at Rest | Cryptographic protection, FIPS-validated | Encryption config, FIPS certificate, key management |
| **AU-2/6/12** Audit Events | Backup events logged, reviewed, protected | Log samples, review records, log integrity |

---

## CMMC 2.0 Level 2 (NIST 800-171r2 Mapping)

| Practice | Backup Requirement | Evidence |
|----------|-------------------|----------|
| **3.8.9** CP.L2-3.8.9 | Backup CUI, protect confidentiality | Encrypted backup, separate storage, access control |
| **3.8.10** CP.L2-3.8.10 | Test backups, verify integrity | Restore test log, hash verification |
| **3.13.11** SC.L2-3.13.11 | Protect CUI at rest | Encryption, key management, FIPS |
| **3.12.1** SI.L2-3.12.1 | Manage flaws (backup software vulns) | Patch management, vulnerability scanning |

---

## Evidence Collection Templates

### Monthly Backup Compliance Pack (Per Client)

```
CLIENT: ________________    MONTH: ________________    PREPARED BY: ________________

✅ BACKUP JOB HEALTH
- All critical jobs successful: [ ] Yes [ ] No (exceptions: _________)
- Failed jobs remediated within SLA: [ ] Yes [ ] No
- New systems added to protection: ________________

✅ RESTORE VALIDATION
- Test performed: [ ] File [ ] VM [ ] DB [ ] SaaS [ ] Bare Metal
- System tested: ________________
- RTO achieved: _____ (target: _____)
- Data integrity verified: [ ] Yes [ ] No
- Tester: ________________ (not backup admin)

✅ ACCESS CONTROL
- Backup admin access reviewed: [ ] Yes [ ] No
- MFA enforced on all backup consoles: [ ] Yes [ ] No
- Break-glass accounts tested: [ ] Yes [ ] No
- Domain Admin overlap check: [ ] Clean [ ] Findings: _________

✅ IMMUTABILITY & OFFSITE
- Object Lock / WORM verified: [ ] Yes [ ] No
- Offsite replication lag: _____ (target: < _____)
- Cloud storage bill reviewed: [ ] Yes [ ] No

✅ SAAS BACKUP
- M365 coverage: Exchange [ ] SharePoint [ ] OneDrive [ ] Teams [ ] Planner
- Google Workspace coverage: [ ] Gmail [ ] Drive [ ] Shared Drives [ ] Calendar
- Salesforce coverage: [ ] Data [ ] Metadata
- Granular restore test: [ ] Passed [ ] Failed

✅ COMPLIANCE ARTIFACTS UPDATED
- [ ] DR runbook
- [ ] Responsibility matrix (RACI)
- [ ] Retention schedule
- [ ] Encryption key inventory
- [ ] Vendor DPA/BAA status

SIGNATURE: ________________    DATE: ________________
```

### Quarterly Deep Dive (QBR-Ready)

```
CLIENT: ________________    QUARTER: ________________

EXECUTIVE SUMMARY
─────────────────
Overall Backup Posture: [ ] Maturing [ ] Validated [ ] Optimizing [ ] At Risk
Key Risk: ____________________________________________________________
Recommendation: ______________________________________________________

TIER VALIDATION
───────────────
| Tier | System | Claimed RTO | Validated RTO | Claimed RPO | Validated RPO | Last Test |
|------|--------|-------------|---------------|-------------|---------------|-----------|
| 0    | AD     | 1 hr        | 47 min ✅      | 15 min      | 12 min ✅      | 2026-05-15|
| 1    | SQL    | 4 hr        | 3.2 hr ✅      | 1 hr        | 45 min ✅      | 2026-05-10|
| 2    | File   | 24 hr       | Untested ❌    | 4 hr        | Unknown ❌     | Never     |

ASSUMPTION REGISTER (New This Quarter)
──────────────────────────────────────
1. "Client knows all Tier 0 systems" → Validated: NO → Action: Dependency workshop scheduled
2. "Immutable bucket survives admin compromise" → Validated: YES → Evidence: Pen test report
3. "SaaS backup covers Teams structure" → Validated: NO → Action: Vendor feature request

CREDENTIAL HYGIENE
──────────────────
- Backup console admins: ___ (was ___)
- Domain Admin overlap: ___ (was ___)
- Break-glass tested: [ ] Yes [ ] No
- MFA compliance: ___%

VENDOR RISK
───────────
- Backup platform: __________ Version: ____ Support until: ____
- Cloud storage: __________ Contract renewal: ____ Egress cost: $____/TB
- SaaS backup: __________ Renewal: ____ Coverage gaps: __________

CLIENT DECISIONS NEEDED
────────────────────────
1. Fund Tier 2 restore testing ($____/quarter): [ ] Approved [ ] Deferred [ ] Declined
2. Add Planner/Lists to M365 backup (+$____/user): [ ] Approved [ ] Deferred [ ] Declined
3. Implement break-glass YubiKeys ($____): [ ] Approved [ ] Deferred [ ] Declined

NEXT QUARTER PRIORITIES
───────────────────────
1. ____________________________________________________________
2. ____________________________________________________________
3. ____________________________________________________________

SIGN-OFF
────────
MSP vCIO: ________________    Client Exec Sponsor: ________________    Date: ________________
```

---

## Evidence Mapping Quick Reference

| Framework | Must-Have Backup Evidence |
|-----------|--------------------------|
| **SOC 2** | Restore test logs, access reviews, monitoring alerts, change management |
| **HIPAA** | Contingency plan, data backup plan, DR plan, test results, encryption proof, BAA |
| **PCI-DSS** | CHD encryption in backup, key management, access control, audit logs, IR playbook |
| **GDPR** | DPIA, DPA chain, restore capability, erasure procedure, retention justification |
| **NIST 800-53** | CP-6/9/10 test logs, SC-28 encryption, offsite proof, separate storage proof |
| **CMMC L2** | CUI backup encryption, integrity verification, flaw management |

---

*Reference: Compliance Mapping | Chiron | Backup Advisor Skill | August 2026*
*Model: nvidia/nemotron-3-ultra-550b-a55b:free | Provider: openrouter | Type: Reference Guide*