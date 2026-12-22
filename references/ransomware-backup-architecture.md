# Ransomware-Resilient Backup Architecture

> **Purpose**: Reference architecture for backup systems that survive ransomware attacks where the adversary has compromised domain admin, backup admin, and network access.
>
> **Threat Model**: Attacker has:
> - Domain Admin credentials
> - Backup Admin console credentials
> - Network access to backup infrastructure
> - Ability to delete/modify/encrypt any system they can authenticate to

---

## Core Principle

> **Immutable storage with compromised credentials = mutable storage.**
>
> The *access path* to immutability must be independently secured from the production identity plane.

---

## Architecture Layers

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         RANSOMWARE-RESILIENT BACKUP ARCHITECTURE            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐   │
│  │  PRODUCTION      │     │  BACKUP          │     │  IMMUTABLE       │   │
│  │  IDENTITY PLANE  │     │  MANAGEMENT      │     │  STORAGE PLANE   │   │
│  │  ──────────────  │     │  PLANE           │     │  ──────────────  │   │
│  │  • Domain Admins │     │  ──────────────  │     │  • S3 Object Lock│   │
│  │  • Backup Admins │────▶│  • Backup Console│     │  • Wasabi/Backblaze│  │
│  │  • Service Accts │     │  • API/Automation│────▶│  • Azure Immutable│   │
│  │  • M365 Admins   │     │  • Schedulers    │     │  • TrueNAS WORM  │   │
│  └────────┬─────────┘     └────────┬─────────┘     └────────┬─────────┘   │
│           │                        │                        │              │
│           │  COMPROMISED           │  COMPROMISED           │  PROTECTED   │
│           │  (Assumed)             │  (Assumed)             │  (If architected)│
│           ▼                        ▼                        ▼              │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │                    ACCESS CONTROL BOUNDARY                            │  │
│  │  ────────────────────────────────────────────────────────────────   │  │
│  │  • Separate auth domain for backup management (Entra ID tenant,     │  │
│  │    Okta org, or dedicated AD forest with NO trust to production)    │  │
│  │  • Break-glass accounts: Physical MFA (YubiKey), stored in safe     │  │
│  │  • No shared credentials between planes                             │  │
│  │  • Backup console MFA enforced — no exceptions                      │  │
│  │  • API tokens scoped, rotated, monitored                            │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                    │                                        │
│                                    ▼                                        │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │                    DECEPTION & DETECTION LAYER                        │  │
│  │  ────────────────────────────────────────────────────────────────   │  │
│  │  • Canary/honeypot backup shares (alert on access)                  │  │
│  │  • Backup deletion attempt alerts (SIEM: backup admin + delete)     │  │
│  │  • Mass encryption detection on backup targets (file entropy)       │  │
│  │  • Immutable storage API call monitoring (DeleteObject, PutObject   │  │
│  │    LegalHold, Retention)                                            │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Credential Isolation: The Critical Control

| Bad Practice | Resilient Practice |
|--------------|-------------------|
| Backup admin = Domain Admin | Backup admin = Dedicated account in separate identity plane |
| Service accounts in Domain Admins | Service accounts: least privilege, no interactive logon |
| Same M365 admin backs up M365 | SaaS backup uses dedicated app registration, separate admin |
| Veeam console auth = AD | Veeam console auth = Entra ID / Okta / dedicated AD (no trust) |
| Break-glass = shared password in KeePass | Break-glass = YubiKey in physical safe, dual control |
| API tokens never rotated | API tokens: 90-day rotation, scoped, alert on use |

**Validation Test**: "If I have Domain Admin + Backup Admin creds, can I delete immutable backups?"
- **Yes** → Architecture fails
- **No** → Architecture holds (test quarterly)

---

## Immutable Storage Implementation Patterns

### Pattern 1: Cloud Object Lock (Recommended for MSPs)
```
Veeam/Commvault/Restic ───▶ S3 API ───▶ Wasabi / Backblaze B2 / AWS S3 / Azure Blob
                                    │
                                    ▼
                            Object Lock Enabled
                            - Compliance Mode (WORM)
                            - Retention: 90 days minimum
                            - Legal Hold capability
                            - Separate AWS/GCP/Azure account
                            - Separate billing, separate IAM
                            - No cross-account roles from production
```

**MSP Operational Model**: One immutable bucket per client, MSP manages via dedicated IAM user with `PutObject` + `PutObjectRetention` + `PutObjectLegalHold` ONLY. No `DeleteObject`, no `DeleteBucket`.

### Pattern 2: On-Premises WORM (TrueNAS / MinIO / Dell ECS / Scality)
```
Backup Server ───▶ S3 API / NFS ───▶ TrueNAS (ZFS) / MinIO
                                    │
                                    ▼
                            WORM/Retention Lock
                            - Compliance mode
                            - Auto-commit on write
                            - Separate management NIC/VLAN
                            - Root creds in physical safe
```

### Pattern 3: Physical Air Gap (Tape / Removable Disk)
```
Backup Server ───▶ Tape Library / RDX / USB HDD ───▶ Offline Media
                                    │
                                    ▼
                            Media ejected, stored offsite
                            - No network path exists
                            - Restore requires physical media + standalone drive
                            - Test: Quarterly full restore from tape
```

---

## Recovery Priority Matrix (Pre-Defined)

| Priority | Systems | RTO | Dependencies | Restore Order |
|----------|---------|-----|--------------|---------------|
| **P0** | Active Directory, DNS, DHCP, PKI/CA | < 1 hr | None (foundation) | 1st |
| **P1** | Core DB (SQL, Oracle, PostgreSQL), ERP, CRM | < 4 hr | AD, DNS, Certs | 2nd |
| **P2** | Email (on-prem), File Shares, App Servers | < 8 hr | AD, DNS, DB | 3rd |
| **P3** | Monitoring, Backup Server, Ticketing, Docs | < 24 hr | AD, DNS | 4th |
| **P4** | Workstations, Dev/Test, Archives | Days | — | 5th |

**Key Insight**: Backup server itself is P3 — but *backup credentials* and *encryption keys* are P0. If you can't access the backup console or decrypt data, P0-P2 are unrecoverable.

---

## Encryption Key Management

| Scenario | Key Storage | Recovery |
|----------|-------------|----------|
| **Veeam/Backup Software Encryption** | Software keystore (on backup server) | **FAIL** if backup server encrypted |
| **Hardware Security Module (HSM)** | nShield, Luna, CloudHSM | Survives backup server loss; need HSM creds |
| **Split Knowledge (Shamir's Secret Sharing)** | 3 of 5 shares: MSP principal, client exec, legal, offline, backup | Survives any 2 losses; complex but resilient |
| **Cloud KMS (AWS KMS, Azure Key Vault, GCP KMS)** | Cloud KMS with key policies | Survives on-prem loss; need cloud creds + KMS policy |
| **Passphrase (Last Resort)** | Printed, sealed, in fire safe, two locations | Survives everything; human-dependent |

**Recommendation**: Cloud KMS for cloud backups, HSM for on-prem, split-knowledge for Tier 0. **Never** store keys only on the backup server.

---

## Detection Rules (SIEM / Blumira Integration)

| Rule Name | Logic | Severity | Response |
|-----------|-------|----------|----------|
| **Backup Admin Anomaly** | Backup console login from new geo/IP/device + privileged action | High | Alert SOC, require MFA re-auth |
| **Mass Backup Deletion** | > 5 backup objects deleted in 5 min by same identity | Critical | Auto-disable identity, page on-call |
| **Immutable Storage Tampering** | API call: DeleteObject, PutObjectRetention (reduction), DeleteBucket on locked bucket | Critical | Alert + isolate identity |
| **Backup Encryption Change** | Encryption key rotated / disabled / algorithm changed | High | Verify authorized change |
| **Offsite Replication Stopped** | Replication job fails 3+ cycles / disabled | High | Investigate — ransomware precursor |
| **Canary Backup Access** | Any read/write to honeypot backup share | Critical | Immediate isolation — active compromise |

---

## Blumira + Twingate Integration Points

| Blumira (Detection) | Twingate (Access) |
|---------------------|-------------------|
| Detects credential theft via anomalous backup console access | Enforces device posture + MFA for backup console access |
| Alerts on mass file encryption on backup targets | Segments backup management plane from production via ZTNA |
| Correlates backup admin activity with endpoint EDR | Provides break-glass access to backup console during IdP outage |
| Monitors for backup job modification/disabling | Ensures only authorized devices reach backup API endpoints |

---

## Validation Checklist (Quarterly)

| Check | Method | Pass Criteria |
|-------|--------|---------------|
| Credential isolation | Attempt to access backup console with Domain Admin creds | Access denied |
| Immutable storage | Attempt to delete object in locked bucket via compromised creds | Delete fails (403/AccessDenied) |
| Break-glass works | Use physical YubiKey from safe to login to backup console | Login succeeds, audit logged |
| Keys recoverable | Simulate backup server loss — decrypt test backup from offsite | Decryption succeeds |
| DR network isolation | Restore Tier 0 to isolated VLAN — no production access | Network segmented |
| SaaS backup separate | Compromise M365 Global Admin — can they delete SaaS backups? | No — separate app registration |
| Detection fires | Trigger canary / mass delete / immutable tamper in test | Alert fires within 5 min |

---

## Common Architecture Failures

| Failure | Why It Happens | Fix |
|---------|----------------|-----|
| "Immutable" bucket deleted by compromised admin | Same IAM user has `s3:DeleteObject` + `s3:PutObjectRetention` | Split permissions: Writer (Put+Retention) ≠ Deleter (requires break-glass) |
| Backup server encrypted, keys on same server | Default config stores encryption keys locally | External KMS / HSM / split knowledge |
| Veeam console on domain-joined server, Domain Admin = Backup Admin | Convenience | Dedicated management plane, no domain trust |
| Offsite replicate to same cloud account | "Easier to manage" | Separate account, separate billing, no cross-account roles |
| SaaS backup uses same admin as production | "One less login" | Dedicated app registration, least privilege, separate MFA |
| Break-glass password in password manager (same vault) | "Secure enough" | Physical token in physical safe, dual control |

---

## Cost vs. Resilience Decision Matrix

| Control | Cost | Effort | Resilience Gain | MSP Tier |
|---------|------|--------|-----------------|----------|
| Separate identity plane (Entra ID/Oktа) | $ | Medium | High | All |
| Cloud Object Lock (Wasabi/Backblaze) | $$ | Low | High | All |
| HSM / Cloud KMS for keys | $$$ | Medium | High | Tier 0/1 clients |
| Physical air gap (tape/RDX) | $$ | High | Maximum | Regulated clients |
| Deception (canary shares) | $ | Low | Medium (detection) | All |
| Break-glass YubiKeys + safe | $ | Low | High (access recovery) | All |
| Quarterly credential compromise test | Time | Medium | High (validation) | All |

---

*Reference: Ransomware Backup Architecture | Chiron | Backup Advisor Skill | August 2026*
*Model: nvidia/nemotron-3-ultra-550b-a55b:free | Provider: openrouter | Type: Reference Guide*