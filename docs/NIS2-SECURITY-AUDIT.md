# NIS2 Security Audit Checklist
## Compliance Framework for Awesome Phone-Call Agents

**Document ID:** AUDIT-PHCALL-01  
**Version:** 0.1 Draft  
**Date:** 2026-09-09  
**Audience:** Maintainers / Contributors / Compliance Review  
**Owner:** Security & Compliance Team  
**Related to:** Directive (EU) 2022/2555 (NIS2)  

---

## Overview

This checklist helps ensure that **phone-call agent skills, apps, and plugins** in this repository meet essential **NIS2 security and evidence-integrity requirements**. Adapted from the AuditorSEC control framework for operational continuity, crypto-agility, and human accountability.

> **Integrity of evidence** · **Operational continuity** · **Regulatory support (not determination)** · **Crypto-agility** · **Human accountability** · **Transparency to the user**

---

## Phase 1: Scoping & Classification

### 1.1 Determine subject status and criticality
- [ ] **Identify if this skill/app touches critical infrastructure:**
  - Is it used by an Essential (istotni) or Important (ważne) subject per NIS2?
  - Does it create, monitor, or control calls affecting critical sectors (energy, healthcare, finance, water, telecom)?
  - Answer: ______
  
- [ ] **Document the data flow:**
  - What data enters the skill? (e.g., customer phone numbers, medical info, financial records)
  - What data exits? (e.g., call transcripts, structured results, audit logs)
  - Is any personal data processed? (GDPR / local law applicability)
  - Answer: ______

- [ ] **List all side effects:**
  - Does the skill place real phone calls, create jobs, or schedule events?
  - Does it modify external systems (CRM, database, calendar)?
  - Answer: ______

### 1.2 Inventory of systems and integrations
- [ ] **Map integrations to security zones:**
  - CALL-E API endpoint(s): ______
  - External services (Zapier, n8n, Dify, HubSpot, etc.): ______
  - Credential storage (env vars, secrets manager): ______
  - Logging/monitoring systems: ______

---

## Phase 2: Governance & Risk Management

### 2.1 Ownership and accountability
- [ ] **Owner and maintainer identified:**
  - Name: ______
  - Contact: ______
  - Escalation procedure documented? (yes/no)

- [ ] **Code review and approval process:**
  - Are all PRs reviewed before merge? (yes/no)
  - Are there explicit safety sign-offs for skills that place calls? (yes/no)
  - Is there a human sign-off gate for AI-generated output? (yes/no)

### 2.2 Consent and disclosure
- [ ] **Consent gated:**
  - Does the skill require explicit user consent before placing a call? (yes/no)
  - Is consent fresh (per-run, not cached across sessions)? (yes/no)
  - Is the disclosure in plain language? (yes/no)
  
- [ ] **Automation disclosure:**
  - Does the script explicitly state that the call is AI-generated? (yes/no)
  - Example language: "This is an automated call from [Company]. Press X to speak to a human."

### 2.3 Supply chain and third-party risk
- [ ] **Third-party dependencies audited:**
  - List all npm/pip packages: ______
  - Are they pinned to specific versions? (yes/no)
  - Do they have known CVEs? (Check npm audit, pip-audit) (yes/no)
  - Who maintains them? (first-party, well-known, unknown?) ______

- [ ] **API provider integrity:**
  - Is the CALL-E API endpoint pinned to an exact origin? (yes/no)
  - Are bearer tokens isolated from code? (yes/no)
  - Is there a fallback or continuity plan if the API goes down? (yes/no)

---

## Phase 3: Technical & Operational Security

### 3.1 Access control and authentication
- [ ] **Secrets management:**
  - Are API keys, phone numbers, and credentials stored in environment variables or a secrets manager? (yes/no)
  - Are they never logged or exposed in debug output? (yes/no)
  - Is there a credential rotation policy? (yes/no)

- [ ] **MFA and authorization:**
  - If the skill requires live-call activation, is MFA enforced? (yes/no)
  - Is there a per-run authorization token bound to the specific call intent? (yes/no)
  - Example: Fresh `LiveCallIntent` tied to run ID, destination, and user identity.

### 3.2 Data protection and encryption
- [ ] **Data in transit:**
  - Are all API calls over HTTPS? (yes/no)
  - Is TLS version pinned to 1.2+ ? (yes/no)
  - Is certificate validation enabled? (yes/no)

- [ ] **Data at rest:**
  - Are transcripts and call results encrypted? (yes/no)
  - Are phone numbers masked in logs and exports? (yes/no)
  - Is there a data retention policy (e.g., delete after 30 days)? (yes/no)
  - Retention period: ______

- [ ] **Crypto-agility:**
  - Is there a plan to migrate from RSA/SHA-256 to post-quantum (ML-KEM, ML-DSA) algorithms? (yes/no)
  - Documentation: ______

### 3.3 Network and system security
- [ ] **Input validation:**
  - Are phone numbers validated as strict E.164 format? (yes/no)
  - Are input payloads size-limited? (yes/no)
  - Are there injection / prompt-injection protections? (yes/no)

- [ ] **Error handling:**
  - Are stack traces hidden from end users? (yes/no)
  - Are errors logged securely without exposing sensitive data? (yes/no)

- [ ] **Dependency and patch management:**
  - Is there a process for monitoring CVEs in dependencies? (yes/no)
  - How often are dependencies updated? (weekly/monthly/ad-hoc?) ______
  - Is there a regression test suite run on every update? (yes/no)

---

## Phase 4: Incident Response & Reporting

### 4.1 Monitoring and detection
- [ ] **Logging and audit trail:**
  - Is every call placement attempt logged with timestamp, user, intent, and outcome? (yes/no)
  - Can audit logs be exported for compliance review? (yes/no)
  - Are logs immutable or strongly versioned? (yes/no)

- [ ] **Anomaly detection:**
  - Is there alerting for unusual call patterns (bulk calls, same number repeatedly, etc.)? (yes/no)
  - Are alerts sent to a named owner within ____ minutes?

### 4.2 Incident response procedures
- [ ] **Incident response plan:**
  - Is there a documented response playbook (discovery → assessment → mitigation → communication)? (yes/no)
  - Contact information: ______
  - Escalation window (NIS2: 24 hours early warning, 72 hours full notification): ______

- [ ] **Rollback and recovery:**
  - Can a deployed skill be disabled within 1 hour? (yes/no)
  - Are there automated rollback triggers (e.g., error rate > 5%)? (yes/no)
  - Rollback procedure: ______

### 4.3 Testing and drills
- [ ] **Dry-run and mock paths:**
  - Does every skill with side effects have a `--mode mock` or `--mode preview` option? (yes/no)
  - Can a skill be tested without placing a real call? (yes/no)
  - Example: ______

- [ ] **Regular exercises:**
  - When was the last incident response drill conducted? (date: ______)
  - Are there quarterly tabletop exercises? (yes/no)

---

## Phase 5: Business Continuity & Backup

### 5.1 Evidence and audit trail preservation
- [ ] **Versioned evidence packages:**
  - Is every call result packaged with owner, timestamp, and hash for integrity verification? (yes/no)
  - Can evidence be exported for audit? (yes/no)
  - Export format (JSON, SARIF, CSV): ______

- [ ] **Source code version control:**
  - Is the skill versioned in Git with signed commits? (yes/no)
  - Is there a changelog (CHANGELOG.md or similar)? (yes/no)
  - Are breaking changes flagged clearly? (yes/no)

### 5.2 Backup and recovery
- [ ] **Data backup:**
  - Are call transcripts and results backed up? (yes/no)
  - Are backups encrypted and tested for recovery? (yes/no)
  - Backup schedule: ______
  - Recovery time objective (RTO): ______
  - Recovery point objective (RPO): ______

- [ ] **Continuity plan:**
  - If the main CALL-E API is unavailable, is there a fallback provider or manual escalation? (yes/no)
  - Continuity plan documentation: ______

---

## Phase 6: Compliance & Audit Trail

### 6.1 Regulatory mapping
- [ ] **NIS2 Article 21 controls mapping:**
  - Is the skill mapped to specific NIST CSF / ISO 27001 / CIS Controls? (yes/no)
  - Document control cross-reference: ______

- [ ] **GDPR / local data-protection law:**
  - Is personal data processing documented in a Data Processing Agreement (DPA)? (yes/no)
  - Is there a Data Protection Impact Assessment (DPIA)? (yes/no)
  - Is there an opt-out or deletion request procedure? (yes/no)

### 6.2 Evidence package metadata
Every skill should generate evidence bundles with:
- [ ] **Owner:** (name, role, contact)
- [ ] **Timestamp:** (ISO 8601 UTC)
- [ ] **Retention period:** (e.g., 30 days, 1 year)
- [ ] **Integrity reference:** (hash, signature, or chain link)
- [ ] **No absolute compliance claims:** (never output "NIS2-compliant", "guaranteed detection", etc.)

### 6.3 Documentation
- [ ] **README** for the skill includes:
  - [ ] What it does (one-line purpose)
  - [ ] What data it touches
  - [ ] What side effects it creates
  - [ ] How to use it safely (dry-run example)
  - [ ] Consent and disclosure language
  - [ ] Cancellation and rollback procedure
  - [ ] Contact for issues

- [ ] **Safety reference** (e.g., `/references/safety.md`) documents:
  - [ ] Consent gating
  - [ ] Credential boundaries
  - [ ] Cancellation logic
  - [ ] Duplicate-job prevention
  - [ ] Medical, legal, financial boundaries

---

## Phase 7: Remediation & Continuous Improvement

### 7.1 Risk matrix
| Control ID | Finding | Severity | Owner | Target Date | Status |
|---|---|---|---|---|---|
| AUDIT-1.1 | _____ | High/Med/Low | _____ | _____ | _____ |
| AUDIT-1.2 | _____ | High/Med/Low | _____ | _____ | _____ |

### 7.2 Remediation roadmap
- [ ] **Immediate (within 1 week):**
  - [ ] ______
  - [ ] ______

- [ ] **Short-term (within 1 month):**
  - [ ] ______
  - [ ] ______

- [ ] **Long-term (within 3 months):**
  - [ ] ______
  - [ ] ______

### 7.3 Annual review
- [ ] Last audit date: ______
- [ ] Next audit date: ______
- [ ] Changes since last audit: ______

---

## Sign-Off

| Role | Name | Date | Signature |
|---|---|---|---|
| Skill Owner | ______ | ______ | ______ |
| Security Lead | ______ | ______ | ______ |
| Compliance Officer | ______ | ______ | ______ |

---

## Notes & References

- **NIS2 Directive (EU) 2022/2555:** [https://eur-lex.europa.eu/eli/dir/2022/2555/oj](https://eur-lex.europa.eu/eli/dir/2022/2555/oj)
- **NIST Cybersecurity Framework:** [https://www.nist.gov/cyberframework](https://www.nist.gov/cyberframework)
- **ISO/IEC 27001:** [Information security management](https://www.iso.org/standard/27001)
- **AuditorSEC Value Hierarchy:** Integrity · Continuity · Regulatory support · Crypto-agility · Accountability · Transparency
- **This repository:** [github.com/romanchaa997/awesome-phone-call-agents](https://github.com/romanchaa997/awesome-phone-call-agents)

**End of AUDIT-PHCALL-01**
