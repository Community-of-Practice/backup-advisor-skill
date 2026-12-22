# Restore Test Runbook Template

> **Purpose**: Standardized, version-controlled runbook for each restore test type. Execute, document, version.
>
> **Usage**: Copy to `/client-runbooks/<client>/<test-type>-<system>.md`, customize, execute, commit.

---

## Runbook Header

```
RESTORE TEST RUNBOOK
====================
Client: _________________________
System: _________________________
Tier: ____ (0=Critical, 1=High, 2=Standard, 3=Archive, 4=SaaS)
Test Type: [ ] File  [ ] VM  [ ] Database  [ ] Bare Metal  [ ] SaaS  [ ] Offsite  [ ] Credential Recovery
Claimed RTO: _____  Claimed RPO: _____
Runbook Version: _____  Last Validated: _____
Author: ________________  Reviewer: ________________
```

---

## 1. Prerequisites

### Access Requirements
- [ ] Backup console access (URL: ________________)
- [ ] Target restore environment access (vCenter/ESXi/Hyper-V/Azure/AWS/GCP)
- [ ] Network access to isolated restore VLAN (VLAN ID: ____)
- [ ] Credentials:
  - [ ] Backup admin (standard)
  - [ ] Break-glass / emergency (if testing credential recovery)
  - [ ] Target hypervisor/cloud
  - [ ] Application/admin (for validation)
- [ ] Tools installed: ________________ (e.g., Veeam Console, Restic, Rclone, AWS CLI)

### Environmental Requirements
- [ ] Isolated restore network configured (no production access)
- [ ] Target storage capacity: _____ GB available
- [ ] Target compute resources reserved
- [ ] DNS/DHCP available in restore network (or static IP plan)
- [ ] Time sync verified (NTP)

### Data Point Selection
- [ ] Restore point selected: [ ] Latest  [ ] -1 day  [ ] -7 days  [ ] -30 days  [ ] Specific: ________________
- [ ] Restore point verified as "successful" in backup console
- [ ] Application-consistent snapshot confirmed (VSS/SQL dump/agent)

---

## 2. Step-by-Step Procedure

> Numbered, imperative, with expected duration. Screenshot checkpoints marked 📸.

### Phase 1: Preparation (Target: ___ min)

| Step | Action | Expected Duration | Checkpoint |
|------|--------|-------------------|------------|
| 1.1 | Log into backup console with test credentials | 2 min | 📸 Console dashboard |
| 1.2 | Navigate to restore wizard for [system] | 1 min | 📸 Restore wizard |
| 1.3 | Select restore point: ________________ | 1 min | 📸 Restore point selected |
| 1.4 | Choose restore target: Isolated VLAN / ________________ | 2 min | 📸 Target config |
| 1.5 | Configure network: Static IP ___________ / DHCP | 2 min | 📸 Network config |
| 1.6 | Initiate restore | 1 min | 📸 Restore started |

### Phase 2: Restore Execution (Target: ___ min)

| Step | Action | Expected Duration | Checkpoint |
|------|--------|-------------------|------------|
| 2.1 | Monitor restore progress | ___ min | 📸 Progress > 50% |
| 2.2 | Restore complete — verify status "Success" | 1 min | 📸 Success status |
| 2.3 | Record actual restore duration: _____ min | 1 min | 📸 Duration log |

### Phase 3: Validation (Target: ___ min)

| Step | Action | Command/Method | Expected Result | Checkpoint |
|------|--------|----------------|-----------------|------------|
| 3.1 | System boots / service starts | Console / RDP / SSH | Login prompt / service running | 📸 Boot screen |
| 3.2 | Network connectivity | `ping <gateway>`, `nslookup <internal>` | Reachable, resolves | 📸 Ping output |
| 3.3 | Application health check | `curl http://app/health` / DB query | HTTP 200 / query returns data | 📸 Health output |
| 3.4 | Data integrity verification | Checksum / row count / app-level check | Matches source | 📸 Verification |
| 3.5 | Permissions / ACLs intact | `icacls` / `getfacl` / app perm check | Matches baseline | 📸 Permissions |
| 3.6 | Dependencies resolved | Test AD auth, DNS, certs, license | All functional | 📸 Dependency tests |

### Phase 4: Cleanup (Target: ___ min)

| Step | Action | Checkpoint |
|------|--------|------------|
| 4.1 | Delete / power off restored system | 📸 Deletion confirmed |
| 4.2 | Clean up test network resources | 📸 Resources released |
| 4.3 | Revoke temporary credentials (if used) | 📸 Access removed |

---

## 3. Success Criteria (All Must Pass)

| Criterion | Pass/Fail | Evidence |
|-----------|-----------|----------|
| Restore completed without error | [ ] Pass [ ] Fail | |
| System boots / service starts | [ ] Pass [ ] Fail | |
| Application responds to health check | [ ] Pass [ ] Fail | |
| Data integrity verified (checksum/hash/row count) | [ ] Pass [ ] Fail | |
| Permissions/ACLs intact | [ ] Pass [ ] Fail | |
| Network connectivity functional | [ ] Pass [ ] Fail | |
| Dependencies resolved (AD, DNS, certs, licenses) | [ ] Pass [ ] Fail | |
| Completed within claimed RTO: _____ min | [ ] Pass [ ] Fail | Actual: _____ min |
| Evidence package complete (screenshots, logs, video) | [ ] Pass [ ] Fail | |

**Overall Result**: [ ] PASS  [ ] FAIL  [ ] PARTIAL

---

## 4. Failure Handling

| Failure Point | Diagnostic Steps | Escalation |
|---------------|------------------|------------|
| Restore job fails | Check backup console logs, target capacity, network | Backup vendor support if infrastructure |
| System won't boot | Check boot order, drivers, storage controller | Senior engineer |
| App fails health check | Check logs, dependencies, config files | App owner / DBA |
| Data integrity fails | Compare hash, check VSS status, check transaction logs | DBA / App owner |
| Network unreachable | Check VLAN, firewall, IP config, DHCP | Network team |
| Dependencies missing | Verify restore order, check AD/DNS/certs | Architecture review |

---

## 5. Evidence Collection Checklist

- [ ] Screenshots: Console start, progress, success, validation steps
- [ ] Video recording: Full restore + validation (recommended for Tier 0)
- [ ] Hash verification output (file/DB)
- [ ] Backup console logs (exported)
- [ ] Target system logs (boot, app, security)
- [ ] Network captures (if connectivity issues)
- [ ] Signed attestation by tester and observer

**Evidence Location**: `/client-evidence/<client>/restore-tests/<date>_<system>_<test-type>/`

---

## 6. Post-Test Actions

| Action | Owner | Due |
|--------|-------|-----|
| Update runbook if steps changed | Author | Immediate |
| Log result in quarterly tracker | MSP Ops | Same day |
| If FAIL: Create remediation ticket | MSP Lead | Same day |
| If PARTIAL: Document gap in risk register | MSP vCIO | Same week |
| Share summary with client (if client-facing test) | Account Manager | Next QBR |

---

## 7. Sign-Off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Tester (Executor) | | | |
| Observer / Witness | | | |
| Runbook Author (if different) | | | |
| Client Acknowledgment (if applicable) | | | |

---

## Version History

| Version | Date | Author | Changes | Validated By |
|---------|------|--------|---------|--------------|
| 1.0 | | | Initial | |

---

*Template: Restore Test Runbook v1.0 | Chiron | Backup Advisor Skill | August 2026*
*Model: nvidia/nemotron-3-ultra-550b-a55b:free | Provider: openrouter | Type: Runbook Template*
*License: CC-BY-SA 4.0 — Share freely, attribute, adapt for your practice*