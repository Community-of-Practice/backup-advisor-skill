# Backup Tier Classifier Decision Tool

> **Purpose**: Classify systems into tiers based on **business impact** — not technology, not convenience, not "it's a server."
>
> **Usage**: Workshop with client stakeholders. One system per row. Debate the tier until consensus. Document the "why."

---

## The Tier Model

| Tier | Label | RTO | RPO | Business Question | Typical Systems |
|------|-------|-----|-----|-------------------|-----------------|
| **Tier 0** | **Existential** | < 1 hour | < 15 min | "If this is down > 1 hr, the business stops / legal breach / safety issue" | AD, DNS, PKI/CA, Core DB (ERP, EMR, Trading), License servers, Auth providers |
| **Tier 1** | **Critical** | < 4 hours | < 1 hour | "If this is down > 4 hrs, significant revenue loss / client impact / SLA breach" | App servers (ERP, CRM, EMR), Email (on-prem), File shares (active), Payment, Core APIs |
| **Tier 2** | **Important** | < 24 hours | < 4 hours | "If this is down > 24 hrs, painful but survivable; workarounds exist" | Dev/Test (prod-like), Secondary apps, Reporting, BI, Non-prod DB, Monitoring |
| **Tier 3** | **Standard** | < 72 hours | < 24 hours | "If this is down > 3 days, annoying; manual workarounds acceptable" | Workstations, User laptops, Archive file shares, Log servers, Non-critical web |
| **Tier 4** | **Archive** | Days/Weeks | Days | "We keep this for compliance / history; recovery is best-effort" | Compliance archives, Cold backups, Old project data, Regulatory retention |

---

## Classification Workshop Process

### Step 1: Inventory All Systems
> Pull from CMDB, backup console, cloud inventory, SaaS admin centers. No system left behind.

### Step 2: For Each System, Ask the Tier Questions

```
SYSTEM: ___________________________________

1. What breaks first if this system disappears?
   ________________________________________

2. How long until that break becomes a business crisis?
   [ ] Minutes    [ ] < 1 hr    [ ] < 4 hrs    [ ] < 24 hrs    [ ] Days/Weeks

3. How much data loss is tolerable? (Time since last good state)
   [ ] None    [ ] < 15 min    [ ] < 1 hr    [ ] < 4 hrs    [ ] < 24 hrs    [ ] Days

4. Are there manual workarounds? (Paper, spreadsheet, phone, alternate system)
   [ ] None    [ ] Partial (hours)    [ ] Full (days)    [ ] Indefinite

5. Regulatory / Legal / Contractual requirement?
   [ ] Yes — specific RTO/RPO mandated: ________________
   [ ] No

6. Dependency chain — what MUST be up BEFORE this works?
   ________________________________________

7. Who owns the business decision for this system?
   Name: ________________  Title: ________________

PROPOSED TIER: [ ] 0  [ ] 1  [ ] 2  [ ] 3  [ ] 4
RATIONALE: ________________________________________
```

### Step 3: Validate Dependency Order
> **Critical**: Tier 0 systems must restore BEFORE Tier 1 that depend on them.
> Map the restore sequence. If Tier 1 app needs Tier 0 AD, AD restores first.

### Step 4: Client Sign-Off
> Executive sponsor signs the tier assignments. This is the risk acceptance document.

---

## Tier Assignment Worksheet

| System / Service | Type | Proposed Tier | RTO | RPO | Dependencies (Restores Before) | Business Owner | Client Sign-Off | Notes |
|------------------|------|---------------|-----|-----|--------------------------------|----------------|-----------------|-------|
| AD Domain Controllers | Infra | 0 | <1 hr | <15 min | — | | | |
| DNS (Internal) | Infra | 0 | <1 hr | <15 min | AD | | | |
| PKI / CA | Infra | 0 | <1 hr | <15 min | AD, DNS | | | |
| ERP Database (SQL) | App | 0 | <1 hr | <15 min | AD, DNS, CA | | | |
| ERP App Servers | App | 1 | <4 hr | <1 hr | DB, AD, DNS, CA | | | |
| Exchange (On-prem) | App | 1 | <4 hr | <1 hr | AD, DNS, CA | | | |
| File Shares (Dept) | Data | 1 | <4 hr | <1 hr | AD, DNS | | | |
| CRM (Cloud/SaaS) | SaaS | 1 | <4 hr | <1 hr | IdP, DNS | | | |
| Dev/Test Environment | App | 2 | <24 hr | <4 hr | AD, DNS | | | |
| Reporting / BI | App | 2 | <24 hr | <4 hr | DB, AD | | | |
| Monitoring (Zabbix/SCOM) | Infra | 2 | <24 hr | <4 hr | AD, DNS | | | |
| User Workstations | Endpoint | 3 | <72 hr | <24 hr | AD, DNS | | | |
| Archive File Server | Data | 4 | Days | Days | — | | | |
| Compliance Email Archive | Data | 4 | Weeks | Days | — | | | |
| M365 Exchange Online | SaaS | 1 | <4 hr | <1 hr | IdP | | | |
| M365 SharePoint | SaaS | 1 | <4 hr | <1 hr | IdP | | | |
| M365 Teams | SaaS | 1 | <4 hr | <1 hr | IdP | | | |
| Salesforce | SaaS | 1 | <4 hr | <4 hr | IdP | | | |
| GitHub / GitLab | SaaS | 2 | <24 hr | <4 hr | IdP | | | |

---

## Backup Method by Tier (Minimum Standards)

| Tier | Backup Frequency | Retention | Offsite/Immutable | Restore Test Frequency | Method Examples |
|------|------------------|-----------|-------------------|------------------------|-----------------|
| **0** | Continuous / < 15 min | 90 days + yearly | **Required** — separate auth, Object Lock | **Weekly** (rotated operator) | Veeam CDP, SQL log shipping, S3 replication, ZFS sync |
| **1** | Hourly / 4-hourly | 90 days + yearly | **Required** — immutable target | **Monthly** (rotated operator) | Veeam synthetic full, Restic hourly, Rclone sync |
| **2** | Daily | 30 days + quarterly | Recommended | **Quarterly** | Veeam daily, Restic daily, Cloud snapshot |
| **3** | Daily / Weekly | 14-30 days | Optional | **Semi-annual** (spot check) | Agent backup, Folder sync, Cloud backup |
| **4** | Weekly / On-change | Years (compliance) | **Required** — WORM/Object Lock | **Annual** (spot check) | Archive to Glacier/Wasabi/Backblaze, Tape/LTO |

---

## Common Misclassifications (And How to Fix)

| System | Often Classified As | Should Be | Why |
|--------|-------------------|-----------|-----|
| **Backup Server / Veeam Console** | Tier 3 (infra) | **Tier 0** | Without it, *nothing* restores. Config, catalog, keys = existential. |
| **License Servers (FlexLM, KeyServer)** | Tier 3 | **Tier 0** | Apps won't start without licenses. Often forgotten. |
| **Certificate Authority (AD CS)** | Tier 2 | **Tier 0** | Expired certs = broken auth, broken apps, broken trust. |
| **DHCP** | Tier 3 | **Tier 0/1** | No DHCP = no IP = no network = no anything. |
| **NTP / Time Sync** | Ignored | **Tier 0** | Kerberos fails at 5 min skew. AD, certs, SAML all break. |
| **VPN / Remote Access** | Tier 2 | **Tier 1** | If staff can't reach systems, recovery stalls. |
| **Monitoring / Alerting** | Tier 3 | **Tier 2** | Blind recovery = longer RTO. But not existential. |
| **SaaS Admin Console Access** | "Vendor handles" | **Tier 0** | If IdP down, can you reach SaaS backup console? Break-glass needed. |
| **Documentation / Runbook Repo** | Ignored | **Tier 1** | If runbooks are in the burning building, you have no plan. |
| **Password Manager / Secrets Vault** | Tier 2 | **Tier 0** | No creds = no access = no recovery. Break-glass procedure critical. |

---

## Tier Validation Checklist (Per Client)

- [ ] Every system inventoried and tiered
- [ ] Tier 0 ≤ 5 systems (if > 5, re-evaluate — not everything is existential)
- [ ] Dependency map complete (Tier 0 before Tier 1, etc.)
- [ ] RTO/RPO per tier matches backup method capability
- [ ] Offsite/immutable configured for Tier 0-1 (minimum)
- [ ] Restore test schedule matches tier frequency
- [ ] Business owner identified per system
- [ ] Client executive sponsor signed off on tier assignments
- [ ] Risk register includes "system mis-tiered" scenarios
- [ ] Review scheduled quarterly (tiers change as business changes)

---

## Output: Tier Map (Client-Facing One-Pager)

```
CLIENT: ACME CORP                    TIER MAP — Q3 2026                    REVIEW: Q4 2026

TIER 0: EXISTENTIAL (<1 HR / <15 MIN)          OFFSITE: YES  |  TEST: WEEKLY
┌─────────────────────┬──────────┬──────────┬────────────────────────────────────┐
│ System              │ RTO      │ RPO      │ Dependencies                       │
├─────────────────────┼──────────┼──────────┼────────────────────────────────────┤
│ AD Domain Controllers│ <1 hr   │ <15 min  │ —                                  │
│ Internal DNS         │ <1 hr   │ <15 min  │ AD                                 │
│ PKI / CA             │ <1 hr   │ <15 min  │ AD, DNS                            │
│ ERP SQL Cluster      │ <1 hr   │ <15 min  │ AD, DNS, CA                        │
│ License Servers      │ <1 hr   │ <15 min  │ AD, DNS                            │
│ NTP Servers          │ <1 hr   │ <15 min  │ AD, DNS                            │
│ Backup Console (Veeam)│ <1 hr  │ <15 min  │ AD, DNS, Separate Auth             │
│ Secrets Vault        │ <1 hr   │ <15 min  │ AD, Separate Auth                  │
└─────────────────────┴──────────┴──────────┴────────────────────────────────────┘

TIER 1: CRITICAL (<4 HR / <1 HR)                 OFFSITE: YES  |  TEST: MONTHLY
┌─────────────────────┬──────────┬──────────┬────────────────────────────────────┐
│ ERP App Servers     │ <4 hr   │ <1 hr    │ DB, AD, DNS, CA                    │
│ Exchange (On-prem)  │ <4 hr   │ <1 hr    │ AD, DNS, CA                        │
│ File Shares (Corp)  │ <4 hr   │ <1 hr    │ AD, DNS                            │
│ M365 Exchange/SP/OD │ <4 hr   │ <1 hr    │ IdP                                │
│ M365 Teams          │ <4 hr   │ <1 hr    │ IdP                                │
│ VPN / Remote Access │ <4 hr   │ <1 hr    │ AD, CA                             │
└─────────────────────┴──────────┴──────────┴────────────────────────────────────┘

TIER 2: IMPORTANT (<24 HR / <4 HR)               OFFSITE: YES  |  TEST: QUARTERLY
┌─────────────────────┬──────────┬──────────┬────────────────────────────────────┐
│ Dev/Test Environments│ <24 hr  │ <4 hr    │ AD, DNS                            │
│ BI / Reporting      │ <24 hr  │ <4 hr    │ DB, AD                             │
│ Monitoring (Zabbix) │ <24 hr  │ <4 hr    │ AD, DNS                            │
│ Salesforce          │ <24 hr  │ <4 hr    │ IdP                                │
└─────────────────────┴──────────┴──────────┴────────────────────────────────────┘

TIER 3: STANDARD (<72 HR / <24 HR)               OFFSITE: OPT  |  TEST: SEMI-ANNUAL
┌─────────────────────┬──────────┬──────────┬────────────────────────────────────┐
│ User Workstations   │ <72 hr  │ <24 hr   │ AD, DNS                            │
│ Archive File Server │ <72 hr  │ <24 hr   │ —                                  │
└─────────────────────┴──────────┴──────────┴────────────────────────────────────┘

TIER 4: ARCHIVE (DAYS-WEEKS / DAYS)              OFFSITE: WORM |  TEST: ANNUAL
┌─────────────────────┬──────────┬──────────┬────────────────────────────────────┐
│ Compliance Archive  │ Weeks   │ Days     │ —                                  │
│ Legacy Project Data │ Weeks   │ Days     │ —                                  │
└─────────────────────┴──────────┴──────────┴────────────────────────────────────┘

SIGN-OFF: ___________________ (Client Exec)    ___________________ (MSP vCIO)    DATE: ___________
```

---

*Decision Tool: Backup Tier Classifier v1.0 | Chiron | Backup Advisor Skill | August 2026*
*Model: nvidia/nemotron-3-ultra-550b-a55b:free | Provider: openrouter | Type: Classification Framework*
*License: CC-BY-SA 4.0 — Share freely, attribute, adapt for your practice*