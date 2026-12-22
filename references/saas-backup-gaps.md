# SaaS Backup Gaps Reference

> **Purpose**: Comprehensive mapping of what SaaS platforms *don't* back up by default, what native retention covers, and where dedicated backup is required.
>
> **Audience**: MSPs building backup strategies for Microsoft 365, Google Workspace, Salesforce, and other SaaS platforms.

---

## The Core Misconception

> **"SaaS vendors back up my data."**

**Reality**: SaaS vendors provide *infrastructure resilience* (hardware failure, region outage) and *short-term retention* (recycle bins, version history). They do **not** provide:
- Point-in-time recovery beyond their retention window
- Granular restore of individual items/folders/conversations
- Protection against malicious deletion by authorized users
- Protection against ransomware encrypting cloud data
- Legal hold / eDiscovery beyond native tools
- Cross-user / cross-site bulk restore
- Export in portable format (PST, MBOX, JSON, CSV)

**The Shared Responsibility Model applies to data protection too.**

---

## Microsoft 365 Coverage Map

| Data Type | Native Retention | Native Recovery | Gap | Dedicated Backup Needed? |
|-----------|------------------|-----------------|-----|--------------------------|
| **Exchange Online** | | | | |
| Mailbox items (email, calendar, contacts) | Deleted Items: 30 days → Recoverable Items: 14 days (default) → 30 days (max) | Single item recovery via OWA/Powershell | No folder-level restore, no PST export, no point-in-time mailbox restore | **YES** |
| Mailbox (full) | Litigation Hold / Retention Policy: indefinite | eDiscovery export (PST) | Slow, manual, requires admin, no automated schedule | **YES** |
| Public Folders | 30 days deleted item retention | Limited PowerShell restore | No granular item restore, no hierarchy restore | **YES** |
| Shared Mailboxes | Same as user mailboxes | Same | Same | **YES** |
| Resource Mailboxes | Same | Same | Same | **YES** |
| **SharePoint Online** | | | | |
| Document Library files | Version history (500 major by default) | Restore previous version | No site-level point-in-time, no recycle bin for site deletion (93 days only), no permission restore | **YES** |
| List items | Version history | Restore previous version | No list-level restore, no lookup/relationship restore | **YES** |
| Site Collections | Site Recycle Bin: 93 days | Restore deleted site | No point-in-time site restore, no granular content restore across libraries | **YES** |
| **OneDrive for Business** | | | | |
| Files | Version history + Recycle Bin (93 days) | Restore file versions, restore from recycle bin | No point-in-time OneDrive restore, no bulk restore, no permission history | **YES** |
| **Microsoft Teams** | | | | |
| Chat messages (1:1, group) | Retention policies: configurable | eDiscovery / Content Search export | No conversational restore, no thread restore, export is JSON/HTML not Teams format | **YES** |
| Channel messages | Retention policies: configurable | eDiscovery / Content Search export | Same as chat — no "restore to Teams" | **YES** |
| Team structure (channels, tabs, apps, settings) | **NOT BACKED UP** | **NOT RECOVERABLE** | Team deletion = permanent loss of structure, tabs, Planner, Wiki, apps | **CRITICAL** |
| Files in Teams (SharePoint/OneDrive) | Covered by SPO/ODB | Covered by SPO/ODB | Permissions, sharing links, Teams-specific metadata | **YES** |
| Meeting recordings | OneDrive/Stream (90 days default) | Recycle bin / version history | No meeting metadata restore (attendees, chat, notes) | **YES** |
| **Planner / Lists / To Do** | | | | |
| Plans, tasks, buckets | **NOT BACKED UP** | **NOT RECOVERABLE** | Plan deletion = permanent loss | **CRITICAL** |
| **Viva Engage (Yammer)** | Retention policies | eDiscovery export | No community/conversation restore | **YES** |
| **Power Platform** (Power Apps, Flows, Dataverse) | Environment backup (admin) | Environment restore (admin) | No app/flow-level granular restore, 7-day retention default | **YES** |
| **Microsoft Forms** | **NOT BACKED UP** | **NOT RECOVERABLE** | Form deletion = permanent loss | **CRITICAL** |
| **Stream (Classic/SharePoint)** | Video files in SPO/ODB | File-level | No portal/permissions/analytics restore | **YES** |

---

## M365 Retention Policy vs. Backup

| Capability | Retention Policy | Dedicated Backup |
|------------|------------------|------------------|
| Protect against accidental delete | ✅ (within window) | ✅ (indefinite) |
| Protect against malicious admin delete | ❌ (admin can disable policy) | ✅ (separate auth) |
| Point-in-time mailbox restore | ❌ | ✅ |
| Granular item restore (single email, file version) | ⚠️ (manual, limited) | ✅ (automated, UI) |
| Folder / Site / Team structure restore | ❌ | ✅ |
| Cross-user search & restore | ❌ | ✅ |
| Export for legal/leaver | ✅ (eDiscovery) | ✅ (faster, portable) |
| Ransomware recovery (encrypted files) | ❌ (encrypts versions too) | ✅ (pre-encryption snapshot) |
| Compliance proof (immutable, audited) | ⚠️ (policy can change) | ✅ (WORM storage) |
| Cost | Included (E3/E5) | Per-user/month |

---

## Google Workspace Coverage Map

| Data Type | Native Retention | Native Recovery | Gap | Dedicated Backup Needed? |
|-----------|------------------|-----------------|-----|--------------------------|
| **Gmail** | Vault retention rules / Trash: 30 days | Vault search & export (MBOX) | No granular message restore to inbox, no automated schedule, export only | **YES** |
| **Drive (My Drive)** | Trash: 30 days → Vault retention | Vault search & export | No folder-level restore, no permission restore, no sharing link restore | **YES** |
| **Shared Drives** | Trash: 30 days → Vault retention | Vault search & export | Same as My Drive + no drive-level restore | **YES** |
| **Calendar** | **NOT BACKED UP** | **NOT RECOVERABLE** | Event deletion = permanent | **CRITICAL** |
| **Contacts** | **NOT BACKED UP** | **NOT RECOVERABLE** | Contact deletion = permanent | **CRITICAL** |
| **Sites (Classic/New)** | Version history (limited) | Page version restore | No site-level point-in-time, no gadget/embed restore | **YES** |
| **Groups** | **NOT BACKED UP** | **NOT RECOVERABLE** | Group deletion = permanent (emails, files, calendar) | **CRITICAL** |
| **Chat (Google Chat)** | Vault retention | Vault export | No conversational restore | **YES** |
| **Meet Recordings** | Drive retention | Drive file restore | No meeting metadata | **YES** |
| **Keep / Tasks / Jamboard** | **NOT BACKED UP** | **NOT RECOVERABLE** | Permanent loss on delete | **CRITICAL** |

---

## Salesforce Coverage Map

| Data Type | Native Retention | Native Recovery | Gap | Dedicated Backup Needed? |
|-----------|------------------|-----------------|-----|--------------------------|
| **Standard/Custom Objects** | Recycle Bin: 15 days | Restore from Recycle Bin | No field-level restore, no relationship restore, 15-day hard limit | **YES** |
| **Metadata (Objects, Fields, Flows, Apex, Layouts)** | **NOT BACKED UP** | **NOT RECOVERABLE** | Destructive change = permanent (unless Sandbox/Source Control) | **CRITICAL** |
| **Files / Attachments / ContentVersion** | Recycle Bin: 15 days | Restore from Recycle Bin | No version-level restore for ContentVersion | **YES** |
| **Chatter / Feed** | **NOT BACKED UP** | **NOT RECOVERABLE** | Post/comment deletion = permanent | **YES** |
| **Reports / Dashboards** | **NOT BACKED UP** | **NOT RECOVERABLE** | Deletion = permanent | **YES** |
| **Email Templates / Letterhead** | **NOT BACKED UP** | **NOT RECOVERABLE** | Deletion = permanent | **YES** |
| **Permission Sets / Profiles / Roles** | **NOT BACKED UP** | **NOT RECOVERABLE** | Security model destruction = manual rebuild | **CRITICAL** |
| **CPQ / Billing / Industry Clouds** | Varies | Varies | Complex data models, referential integrity | **YES** |

**Salesforce Weekly Export**: CSV zip, weekly, **not a backup** — no referential integrity, no metadata, no automation.

---

## Atlassian Cloud (Jira, Confluence, Bitbucket) Coverage Map

| Data Type | Native Retention | Native Recovery | Gap | Dedicated Backup Needed? |
|-----------|------------------|-----------------|-----|--------------------------|
| **Jira Issues** | Trash: 30 days (Jira Cloud) | Restore from trash | No project-level restore, no workflow/history restore, no bulk | **YES** |
| **Jira Config (Workflows, Schemes, Fields)** | **NOT BACKED UP** | **NOT RECOVERABLE** | Config change = permanent | **CRITICAL** |
| **Confluence Pages/Space** | Trash: 30 days | Restore from trash | No space-level point-in-time, no permission restore | **YES** |
| **Confluence Attachments** | Version history | Restore version | No bulk, no space-level | **YES** |
| **Bitbucket Repos** | Git history (immutable) | Git clone | **Actually well-protected by Git** — but no PR/issue/wiki backup | **PARTIAL** |
| **Bitbucket PRs / Pipelines / Wiki** | **NOT BACKED UP** | **NOT RECOVERABLE** | PR history, pipeline config, wiki = permanent loss | **YES** |

---

## GitHub / GitLab Coverage Map

| Data Type | Native Retention | Native Recovery | Gap | Dedicated Backup Needed? |
|-----------|------------------|-----------------|-----|--------------------------|
| **Git Repositories** | Immutable (Git) | Clone / Push | **Well-protected** — but force push can rewrite history | **MONITOR** |
| **Issues / PRs / Comments / Reviews** | **NOT BACKED UP** | **NOT RECOVERABLE** | Deletion = permanent (API only) | **YES** |
| **Actions / Pipelines / Runners Config** | **NOT BACKED UP** | **NOT RECOVERABLE** | Workflow deletion = permanent | **YES** |
| **Wikis / Pages / Projects (GitHub)** | Git-backed (wiki) | Git restore | Pages = separate repo; Projects = not Git | **PARTIAL** |
| **Organizations / Teams / Permissions** | **NOT BACKED UP** | **NOT RECOVERABLE** | Org destruction = total loss | **CRITICAL** |
| **Secrets / Variables / Environments** | **NOT BACKED UP** | **NOT RECOVERABLE** | Rotation required anyway — but loss = outage | **YES** |

---

## SaaS Backup Solution Evaluation Matrix

| Capability | Veeam M365 | Druva | AvePoint | Metallic | Barracuda | Datto | MSP360 | Restic/Rclone (DIY) |
|------------|------------|-------|----------|----------|-----------|-------|--------|---------------------|
| **M365: Exchange** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ (Graph API) |
| **M365: SharePoint** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ |
| **M365: Teams (chat/channel)** | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ | ❌ |
| **M365: Teams (structure)** | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **M365: OneDrive** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ |
| **M365: Planner/Lists** | ✅ | ⚠️ | ✅ | ⚠️ | ❌ | ❌ | ❌ | ❌ |
| **M365: Power Platform** | ⚠️ | ⚠️ | ⚠️ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Google Workspace** | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **Salesforce (Data)** | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ | ❌ |
| **Salesforce (Metadata)** | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ | ❌ | ❌ |
| **Atlassian Cloud** | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ⚠️ (API) |
| **GitHub/GitLab** | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ⚠️ (API) |
| **Granular Restore** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Point-in-Time Restore** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Cross-User/Site Restore** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **Immutable Storage Option** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (target) | ✅ (target) |
| **Separate Auth Domain** | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ | Manual |
| **MSP Multi-Tenant Portal** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Per-User Pricing** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | N/A |
| **API/Automation** | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ✅ | N/A |

---

## MSP SaaS Backup Service Tiering

| Tier | Coverage | Target Client | Pricing Model |
|------|----------|---------------|---------------|
| **Essential** | M365 Exchange + OneDrive + SharePoint (files only) | Low-regulatory, cost-sensitive | Per user/mo |
| **Standard** | Essential + Teams (chat/channel/files) + Google Workspace | Most SMB/Mid-market | Per user/mo |
| **Comprehensive** | Standard + Planner/Lists/Forms/Power Platform + Salesforce Data + Metadata | Regulated, high SaaS dependency | Per user/mo + platform fee |
| **Full Resilience** | Comprehensive + Atlassian + GitHub/GitLab + Custom Apps + Immutable storage + Quarterly restore tests | Healthcare, Finance, Legal, GovCon | Per user/mo + platform fee + test fee |

---

## Conversation Guide: "Why Do I Need SaaS Backup?"

> **Client**: "Microsoft backs up Office 365, right?"
>
> **MSP**: "Microsoft ensures the *service* stays up. They replicate your data across datacenters so a disk failure doesn't lose your email. But if *you* delete a mailbox, or a compromised admin deletes a SharePoint site, or ransomware encrypts your OneDrive — Microsoft's replication faithfully replicates that deletion/encryption. Their retention policies (30-93 days) help with accidental deletes, but they don't protect against malicious acts, and they don't let you restore a Team's structure, a Planner plan, or a mailbox to last Tuesday. That's what SaaS backup does."

> **Client**: "We have retention policies enabled."
>
> **MSP**: "Retention policies prevent *permanent* deletion within the window — but an admin with Global Admin rights can *disable* the retention policy, then delete. If that admin account is compromised, your protection is gone. SaaS backup stores copies in a separate authentication domain the production admins can't touch."

> **Client**: "It's too expensive."
>
> **MSP**: "Let's quantify the risk. What's the cost to manually recreate a deleted Team with 50 channels, Planner boards, and 3 years of conversation history? What's the cost if a Salesforce metadata change breaks CPQ and you can't roll back? We can tier coverage — start with Exchange/SharePoint/OneDrive for $X/user, add Teams/Salesforce for $Y. What's your budget for *not* having this?"

---

## Evidence Checklist for SaaS Backup

| Artifact | Location | Frequency |
|----------|----------|-----------|
| SaaS backup job configs (exported) | | Quarterly |
| Coverage report (what's backed up / what's not) | | Monthly |
| Granular restore test log (1 item per platform) | | Monthly |
| Cross-user restore test log | | Quarterly |
| Immutable storage verification (Object Lock status) | | Quarterly |
| Credential isolation test (prod admin ≠ backup access) | | Quarterly |
| Client sign-off on excluded platforms | | Annual QBR |

---

*Reference: SaaS Backup Gaps | Chiron | Backup Advisor Skill | August 2026*
*Model: nvidia/nemotron-3-ultra-550b-a55b:free | Provider: openrouter | Type: Reference Guide*