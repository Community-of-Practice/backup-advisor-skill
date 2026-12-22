# Backup Reality Check Worksheet

> **Community of Practice Session 1 Asset** — "When Good Backups Go Bad" | August 2026
>
> **Purpose**: Not a backup checklist. A *question generator* to expose the gap between "backups ran" and "we can recover."
>
> **Instructions**: Complete with your team *before* the session. Bring gaps, not green checkmarks.

---

## Client Context

| Field | Value |
|-------|-------|
| Client Name | |
| MSP Account Manager | |
| Backup Platform(s) | |
| Session Date | |
| Completed By | |

---

## SECTION 1: What We Know (Documented, Verified, Evidence Exists)

> **Standard**: If you can't produce the evidence in 5 minutes, it belongs in Section 2.

| Domain | Item | Evidence Location | Last Validated | Confidence (1-5) |
|--------|------|-------------------|----------------|------------------|
| **Scope** | All protected systems inventoried | | | |
| | Tier classification (0-4) complete | | | |
| | SaaS platforms covered (M365, Google, Salesforce, etc.) | | | |
| | Critical dependencies mapped (AD→DNS→DB→App) | | | |
| **Schedule** | Backup frequency per tier documented | | | |
| | Backup windows met (no chronic overruns) | | | |
| | Offsite replication schedule verified | | | |
| **Retention** | Retention policy per tier documented | | | |
| | Immutable/offsite retention configured | | | |
| | Legal/compliance holds mapped | | | |
| **Recovery Objectives** | RTO per tier documented (claimed) | | | |
| | RPO per tier documented (claimed) | | | |
| | Client sign-off on RTO/RPO | | | |
| **Procedures** | Restore runbooks exist per tier | | | |
| | Runbooks version-controlled | | | |
| | Credential recovery procedure documented | | | |
| | Break-glass/emergency access defined | | | |

---

## SECTION 2: What We Assume (Undocumented, Untested, "Should Work")

> **Standard**: Be honest. "We assume X" is a valid entry. "We know X" without evidence is not.

| Assumption | Why We Assume It | Risk If Wrong | Owner to Validate |
|------------|------------------|---------------|-------------------|
| Someone knows what to recover first | | | |
| Credentials will be available during incident | | | |
| Dependencies will function after recovery | | | |
| Documented process matches reality | | | |
| Backup console accessible if IdP down | | | |
| Encryption keys recoverable without backup server | | | |
| SaaS backup covers all critical data types | | | |
| Client understands their residual risk | | | |
| Vendor support will respond in our RTO window | | | |
| Network bandwidth sufficient for cloud restore | | | |
| Application consistency achieved (VSS/SQL dumps) | | | |
| Immutable storage actually immutable (cred compromise) | | | |
| Offsite restore tested without primary infra | | | |
| Restore priority order matches business impact | | | |
| New systems auto-added to backup | | | |

---

## SECTION 3: What We Must Validate (Specific Tests, Owners, Deadlines)

> **Standard**: Every row needs: **Test Description**, **Owner**, **Deadline**, **Success Criteria**, **Evidence Format**.

| # | Validation Test | System/Tier | Owner | Deadline | Success Criteria | Evidence Format |
|---|----------------|-------------|-------|----------|------------------|-----------------|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |
| 5 | | | | | | |
| 6 | | | | | | |
| 7 | | | | | | |
| 8 | | | | | | |
| 9 | | | | | | |
| 10 | | | | | | |

**Common Validation Tests to Consider:**
- [ ] Tier 0 VM restore to isolated network by on-call tech (not backup admin)
- [ ] Single file restore from 30/60/90 days ago — verify permissions, version
- [ ] Database point-in-time restore — transactional consistency verified
- [ ] Bare metal restore to dissimilar hardware
- [ ] M365 mailbox item restore from 14 days ago
- [ ] SharePoint site collection restore from 60 days ago
- [ ] Teams channel message restore (chat + files + tabs)
- [ ] Immutable storage delete attempt with compromised admin creds
- [ ] Offsite/cloud restore without primary network/IdP
- [ ] Break-glass credential recovery procedure
- [ ] Encryption key recovery without backup server
- [ ] SaaS backup coverage audit (Planner, Forms, Teams structure, etc.)
- [ ] Runbook execution by tech who didn't write it
- [ ] Dependency order validation (AD before SQL before App)
- [ ] Bandwidth test: restore 1 TB from cloud target to DR site

---

## SECTION 4: Risk Register (Assumption → Impact → Likelihood → Validation → Owner)

> **Standard**: One row per assumption from Section 2 that has material risk.

| ID | Assumption (from Sec 2) | Impact if Wrong (1-5) | Likelihood (1-5) | Risk Score | Validation Test (from Sec 3) | Owner | Target Date | Status |
|----|-------------------------|----------------------|------------------|------------|------------------------------|-------|-------------|--------|
| R1 | | | | | | | | |
| R2 | | | | | | | | |
| R3 | | | | | | | | |
| R4 | | | | | | | | |
| R5 | | | | | | | | |
| R6 | | | | | | | | |

**Risk Score = Impact × Likelihood** | **≥ 12 = Immediate** | **8-11 = This Quarter** | **4-7 = Next Quarter** | **< 4 = Monitor**

---

## SECTION 5: Session Takeaways (Complete During/After Session)

### My "Assumption That Got Me" Story
> What's one thing you believed was protected that turned out not to be?

```
Story: 
Lesson: 
Changed Practice: 
```

### Top 3 Questions I'm Taking Back to My Team
1. 
2. 
3. 

### Validation Tests I'm Adding This Quarter
| Test | System | Owner | Deadline |
|------|--------|-------|----------|
| | | | |
| | | | |
| | | | |

### Client Conversations I Need to Have
| Client | Topic | Desired Outcome |
|--------|-------|-----------------|
| | | |
| | | |

---

## SECTION 6: Commitment & Follow-Up

**I commit to completing the following by [DATE 30 DAYS OUT]:**

- [ ] All Section 3 validations assigned with deadlines
- [ ] Risk register reviewed with client (if applicable)
- [ ] At least one restore test executed and documented
- [ ] One assumption from Section 2 validated or retired
- [ ] Follow-up session scheduled with team

**Signed**: _________________________ **Date**: _______________

**Account Manager Review**: _________________________ **Date**: _______________

---

## Appendix: Quick Reference — Common "Assumption Gaps"

| Category | Common Assumption | Validation Question |
|----------|-------------------|---------------------|
| **Scope** | "All servers are backed up" | "Show me the asset inventory vs. backup job config diff" |
| **Scope** | "SaaS is covered" | "Can you restore a deleted Teams channel with tabs and Planner?" |
| **Schedule** | "Backups run nightly" | "Show me the last 30 days of success/failure — any gaps?" |
| **Retention** | "We keep 90 days" | "Can you restore a file from day 89? Day 1?" |
| **Immutability** | "Backups are immutable" | "Can a compromised backup admin delete them?" |
| **Credentials** | "We have the passwords" | "Can you access the backup console if Azure AD is down?" |
| **Encryption** | "Data is encrypted" | "Can you decrypt a backup without the backup server?" |
| **Dependencies** | "We'll figure it out" | "What's the exact start order: AD, DNS, Certs, SQL, App?" |
| **Testing** | "We test annually" | "When was the last Tier 0 restore by a non-backup-admin?" |
| **Documentation** | "Runbooks are current" | "Run the runbook cold — how many steps fail?" |
| **Client** | "Client knows the risk" | "Has client signed off on the risk register?" |

---

*Template: Backup Reality Check Worksheet v1.0 | Chiron | Community of Practice Session 1 | August 2026*
*Model: nvidia/nemotron-3-ultra-550b-a55b:free | Provider: openrouter | Type: Workshop Template*
*License: CC-BY-SA 4.0 — Share freely, attribute, adapt for your practice*