# Backup Reality Check Reference

> **Core reference for Community of Practice Session 1: "When Good Backups Go Bad"**
>
> Maps the gap between "backup completed successfully" and "we can recover."

---

## The Core Problem

> **A successful backup job is not the same thing as a successful recovery.**
>
> Every experienced IT professional has a story that begins with "we thought we were covered." The hardest lessons rarely come from obvious mistakes — they come from unexpected situations where assumptions, processes, or plans were tested.

---

## Assumption vs. Reality Map

| # | Assumption | Reality Check | Validation Method | Failure Story |
|---|------------|---------------|-------------------|---------------|
| 1 | "Backup completed successfully, so we're protected." | Job success ≠ recoverable data. VSS failures, truncated logs, skipped files, corrupt increments. | **Restore test** — file, VM, DB, bare metal. Not "verify backup" — *restore*. | Client's Veeam showed green for 18 months. Ransomware hit. Last 6 months of increments corrupted by silent VSS writer failure. |
| 2 | "Immutable means nobody can touch it." | Immutable storage ≠ immutable access path. Compromised backup admin creds = mutable data. | **Credential compromise simulation** — can a domain admin delete "immutable" objects? | LockBit compromised backup admin account. Deleted immutable S3 objects via API using valid credentials. Object Lock didn't protect against authorized deletion. |
| 3 | "The client knows what systems matter." | Clients miss: AD, DNS, DHCP, cert authorities, license servers, monitoring, backup server itself. | **Dependency mapping workshop** — "What breaks first if this server dies?" | MSP restored SQL server perfectly. Forgot DNS. App couldn't connect. 4-hour RTO became 12 hours. |
| 4 | "The documentation is accurate." | Docs rot faster than infrastructure. Runbooks reference old IPs, dead creds, decommissioned servers. | **Quarterly doc-vs-reality audit** — run the runbook cold. | Runbook said "restore to ESXi host esxi-03." Host decommissioned 8 months prior. No updated runbook. |
| 5 | "The restore process works under pressure." | Untested restores fail under stress: missing creds, wrong network, license expired, forgotten encryption password. | **Quarterly timed restore drills** — on-call tech, no author help, production-scale data. | 2 AM ransomware. Only person who knew encryption password was on vacation. No break-glass procedure. |
| 6 | "The backup vendor's default settings are enough." | Defaults optimize for *backup success rate*, not *recovery time* or *recovery point granularity*. | **Review every default** against your RTO/RPO. Document why you kept/changed each. | Veeam default: 14 restore points. Ransomware encrypted 21 days prior. Oldest clean restore point was 30 days old. |
| 7 | "We have offsite backups." | Offsite ≠ accessible. Cloud gateway down, internet out, vendor outage, creds in compromised tenant. | **Offsite restore test without primary infrastructure** — separate network, separate creds. | Hurricane took primary site. Cloud connect gateway in same region. No internet at DR site. Offsite backups unreachable. |
| 8 | "SaaS data is backed up by Microsoft/Google." | M365/Google Workspace have retention, not backup. No point-in-time, no granular restore, no ransomware protection. | **Attempt granular restore** — single mailbox to 14 days ago, single SharePoint file version. | Client lost 3 years of Teams chat history. "Microsoft backs it up" — they don't. Third-party SaaS backup required. |

---

## The "Availability ≠ Recoverability" Framework

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        BACKUP MATURITY CONTINUUM                            │
├──────────────┬──────────────────┬──────────────────┬────────────────────────┤
│ Level        │ 0: Hope          │ 1: Checklist     │ 2: Validated           │
├──────────────┼──────────────────┼──────────────────┼────────────────────────┤
│ Mindset      │ "It's backing up"│ "We check the    │ "We've restored it,   │
│              │                  │   green checks"  │   measured it, and    │
│              │                  │                  │   know it works"      │
├──────────────┼──────────────────┼──────────────────┼────────────────────────┤
│ Validation   │ None             │ Job success      │ Restore tests with    │
│              │                  │ emails, capacity │ evidence, RTO/RPO     │
│              │                  │ reports          │ measured, operator    │
│              │                  │                  │ rotation              │
├──────────────┼──────────────────┼──────────────────┼────────────────────────┤
│ Risk         │ Unknown          │ Known unknowns   │ Quantified gaps with  │
│ Visibility   │                  │ (untested areas) │ remediation plans     │
├──────────────┼──────────────────┼──────────────────┼────────────────────────┤
│ Client Conv. │ "We're covered"  │ "Here's the      │ "Here's what we know, │
│              │                  │   backup report" │   what we assume,     │
│              │                  │                  │   what we're testing" │
└──────────────┴──────────────────┴──────────────────┴────────────────────────┘
```

---

## Session 1 Discussion Prompts (From Outline)

### Opening: "The Assumption That Got Us"
> What is one thing you believed was true about a backup strategy that you later learned was incomplete?

**Example answers to seed conversation:**
- "The backup completed successfully, so we were protected."
- "Immutable means nobody can touch it."
- "The client knew what systems mattered."
- "The documentation was accurate."
- "The restore process would work under pressure."
- "The backup vendor's default settings were enough."

### Segment 1: The Backup That Existed... But Didn't Save Us
**Theme: Availability ≠ Recoverability**

Discussion prompts:
- What was backed up?
- What was assumed to be recoverable?
- What was actually needed during the incident?
- What changed afterward?

**Asset**: Backup Reality Check Worksheet (fillable PDF/checklist)

### Segment 2: The Unexpected Failure
**Theme: The Thing Nobody Planned For**

Stories:
- Building loss
- Flood/fire
- Ransomware
- Cloud account compromise
- Lost credentials
- Failed hardware
- Vendor outage
- Human error

Discussion prompt:
> "What was the failure mode nobody had on the disaster recovery plan?"

Tape example:
> A tape backup isn't bad. A tape backup that melts in a warehouse fire is bad. The technology worked. The assumption failed.

### Segment 3: The Backup Plan Review
**Theme: Turning Experience Into Better Decisions**

Goal: Not a "backup score" — help practitioners look at backup plans the way experienced MSPs do: by identifying assumptions, asking better questions, finding where confidence exceeds validation.

Questions a backup strategy should answer (beyond "Are we taking backups?"):
- What happens when we actually need them?
- What assumptions exist in the current backup strategy?
- Which parts of the recovery process have actually been tested?
- What dependencies exist outside of the backup platform itself?
- Who understands the recovery plan besides the person who built it?
- What would happen if the person responsible for backups was unavailable?
- What questions do we ask clients that reveal gaps before an incident occurs?
- Where do backup strategies commonly appear stronger than they actually are?

**Asset**: Backup AI Advisor — AI-assisted review tool

---

## Backup Reality Check Worksheet (Session Asset)

### What We Know (Documented, Verified)
| Item | Evidence | Last Validated |
|------|----------|----------------|
| Systems protected | | |
| Backup frequency | | |
| Retention policies | | |
| Recovery objectives (RTO/RPO) | | |
| Restore procedures exist | | |

### What We Assume (Undocumented, Untested)
| Assumption | Risk if Wrong | Validation Needed |
|------------|---------------|-------------------|
| Someone knows what to recover first | | |
| Credentials will be available | | |
| Dependencies will function after recovery | | |
| Documented process matches reality | | |

### What We Should Validate (Specific Tests, Owners, Deadlines)
| Validation | Owner | Deadline | Evidence Required |
|------------|-------|----------|-------------------|
| Restore testing | | | |
| Recovery timelines | | | |
| Access requirements | | | |
| Documentation accuracy | | | |
| Ownership & responsibility | | | |

---

*Reference: Backup Reality Check | Chiron | Backup Advisor Skill | August 2026*
*Model: nvidia/nemotron-3-ultra-550b-a55b:free | Provider: openrouter | Type: Reference Guide*