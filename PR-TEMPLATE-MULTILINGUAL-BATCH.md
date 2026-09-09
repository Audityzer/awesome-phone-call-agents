# Pull Request: Multilingual Batch Campaign Skill

## Overview
This PR adds a new **scalable, language-aware phone-call batch skill** to the repository, enabling organizations to run large-scale consent-first campaigns (100+ contacts) across multiple languages with full safety gates and audit trails.

**Addresses gap:** Current skills focus on single-call workflows. This skill handles bulk outreach with per-contact idempotency, language routing, rate limiting, and explicit rollback.

---

## What this adds

### New skill: `skills/multilingual-batch-campaign/`
A complete skill for orchestrating batch phone-call campaigns with:
- **CSV/JSON contact list** import (with language, timezone, consent metadata)
- **Multilingual TTS routing** (5+ languages, with customizable templates)
- **Dry-run mode by default** (preview shows first 3 contacts, no calls placed)
- **Mock mode** (test with synthetic fixtures)
- **Live mode** (requires explicit auth token per batch)
- **Per-contact idempotency** (prevents duplicate calls via stable hash)
- **Rate limiting** (configurable calls/minute)
- **Cancellation & rollback** (pause/abort batch, cleanup state)
- **Privacy-first results** (phone numbers masked, transcripts hashed, 30-day expiration)
- **Consent gating** (mandatory automation disclosure in every call)

### Files included

```
skills/multilingual-batch-campaign/
├── SKILL.md                          (spec: purpose, use cases, schema)
├── README.md                         (quick start guide)
├── references/
│   ├── safety.md                     (consent, privacy, GDPR, cancellation)
│   ├── idempotency.md                (state tracking, duplicate prevention)
│   ├── language-templates.md         (TTS setup, script variants)
│   └── batch-schema.md               (detailed input/output JSON specs)
├── scripts/
│   ├── batch-runner.py               (main orchestrator)
│   ├── language-router.py            (language → TTS voice mapping)
│   ├── state-manager.py              (SQLite contact state tracking)
│   ├── idempotency-key.py            (derive stable call IDs)
│   └── dry-run-preview.py            (preview mode rendering)
├── assets/
│   ├── language-scripts/
│   │   ├── en-us.json
│   │   ├── fr-fr.json
│   │   ├── es-es.json
│   │   ├── de-de.json
│   │   └── pl-pl.json
│   ├── example-contacts.csv          (10 fictional test rows)
│   └── example-batch-result.jsonl    (sample output)
├── tests/
│   ├── test_batch_runner.py
│   ├── test_language_router.py
│   ├── conftest.py
│   └── fixtures/
│       └── fictional_contacts.json
└── requirements.txt

docs/NIS2-SECURITY-AUDIT.md           (7-phase compliance checklist)
```

---

## Safety & compliance

✅ **Dry-run first:** All commands use `--mode preview` or `--mode mock` by default.
```bash
python3 -m batch_runner.cli --contacts contacts.csv --mode preview
# Output: shows first 3 contacts, TTS routes, rate limit plan. No calls placed.
```

✅ **Consent gated:** Every live batch requires a fresh `--auth-confirm-batch` token.
```bash
AUTH_TOKEN=$(python3 scripts/auth-token.py --operator alice@example.com)
python3 -m batch_runner.cli \
  --contacts contacts.csv \
  --mode live \
  --auth-confirm-batch $AUTH_TOKEN
```

✅ **Automation disclosure:** Mandatory opening line in every call.
```
"This is an automated phone call from [Campaign]. This is not a real person. 
Press 1 to continue, 2 to remove this number, or hang up."
```

✅ **Privacy-first:** Phone numbers masked (`+1555****567`), transcripts hashed, results expire after 30 days.

✅ **Cancellable:** Pause or abort batch at any time.
```bash
curl -X POST http://localhost:5001/batches/batch_id/cancel \
  -H "Authorization: Bearer $AUTH_TOKEN"
```

✅ **Auditable:** Every call produces a per-contact JSONL record with timestamp, TTS voice, language, disposition, confidence score.

✅ **Idempotent:** Tracks state per contact; if batch is re-run, already-called contacts are skipped.

✅ **Fail-closed:** Ambiguous outcomes (no answer, busy, answering machine) are NOT counted as success.

---

## Testing

```bash
# Install
cd skills/multilingual-batch-campaign
pip install -r requirements.txt

# Unit tests (no live calls)
python3 -m pytest tests/ -v

# Mock mode (test with synthetic data)
python3 -m batch_runner.cli \
  --contacts assets/example-contacts.csv \
  --language-script assets/language-scripts/en-us.json \
  --mode mock

# Preview mode (dry-run)
python3 -m batch_runner.cli \
  --contacts assets/example-contacts.csv \
  --language-script assets/language-scripts/en-us.json \
  --mode preview \
  --preview-count 3
```

Output: `batch-results/batch_YYYYMMDDHHMMSS_results.jsonl`

---

## Validation

```bash
# From repo root:
python3 scripts/validate_repository.py
```

Checks:
- No real phone numbers in examples
- No credentials in code
- All required docs present
- Tests pass with mocks only
- Safety procedures documented

---

## Use cases

### Event confirmation (100 registrants, 5 languages)
Input: CSV with name, phone, language (en/fr/es/de/pl), timezone
Script: "Hi {name}, confirming your attendance at [Event]. Press 1 for yes, 2 for no."
Output: Per-contact ledger with language, response, timestamp

### Government service alert (500 opt-in recipients)
Input: Service opt-in list
Script: "Alert: [Service] will be down [Time]. Press 1 to confirm you received this message."
Output: Delivery proof with timestamps per language, acknowledgement rate

### Multilingual team check-in
Input: Team roster with preferred language
Script: "Checking in: are you available for the [Project] call on [Date]?"
Output: Availability matrix with language breakdown, no-answer handling

---

## Compliance with repo requirements

- ✅ Portability: skill is self-contained in `skills/` folder; can be copied to other agent hosts
- ✅ Provider separation: uses CALL-E API; scheduler is external (orchestration via CLI or dashboard)
- ✅ Safety by default: dry-run first, consent-gated, explicit side effects
- ✅ Dry-run capability: `--mode preview` and `--mode mock`
- ✅ Documentation: SKILL.md, README, safety.md, schema.md, code examples
- ✅ Tests: unit tests + fixtures (no live calls in CI)
- ✅ No credentials in repo: uses env vars
- ✅ No real data: example files use fictional phone numbers
- ✅ Cancellation & rollback: documented and tested
- ✅ No marketing language: technical, factual descriptions only

---

## Related work / gap this fills

**Existing skills (single-call, human-in-the-loop):**
- `call-reminder` — one recurring reminder per context
- `google-form-callback` — one callback per form response
- `service-dispatch-call` — one vendor inquiry per incident
- `phone-approval-gate` — one approval call per deployment

**New skill (batch, scalable, language-aware):**
- `multilingual-batch-campaign` — 100+ parallel calls, language-routed, idempotent, auditable

---

## Optional follow-up (not in this PR)

**React + MUI dashboard** (`apps/typescript/multilingual-batch-dashboard/`)
- Real-time batch progress monitoring
- Per-contact status grid (pending / in-progress / success / failed)
- Disposition & language breakdown charts
- Pause / cancel controls
- Live log tail

Can be submitted as a separate PR.

---

## Checklist for reviewer

- [ ] Dry-run mode works without placing calls
- [ ] Preview output is accurate and helpful
- [ ] Mock mode uses only fictional data
- [ ] Live mode requires explicit auth token
- [ ] Cancellation procedure is tested
- [ ] Rollback procedure is documented
- [ ] Phone numbers are masked in results
- [ ] Transcripts are hashed, not stored
- [ ] Tests pass: `python3 -m pytest tests/ -v`
- [ ] Validation passes: `python3 scripts/validate_repository.py`
- [ ] No real data in examples
- [ ] Documentation is clear and complete
- [ ] No merge conflicts with `main`

---

## Questions / discussion points

1. **Language template expansion:** Should we add more languages beyond en/fr/es/de/pl? (e.g., ja, zh, ar, pt)
2. **Dashboard priority:** Should the React dashboard be part of this PR or a separate follow-up?
3. **TTS provider flexibility:** Are there preferences for TTS fallback if Google Cloud is unavailable?
4. **Rate limit defaults:** Is 5 calls/minute reasonable, or should it be configurable per-org?
5. **Feedback-based script iteration:** Should we add a mechanism for A/B testing different scripts per language?

---

## Related issues / PRs

- Closes: (none yet; this is new work)
- Depends on: stable CALL-E API endpoint + TTS credentials
- Related to: NIS2 compliance auditing (`docs/NIS2-SECURITY-AUDIT.md`)

---

## Author notes

This contribution grew out of a need for large-scale, language-aware outreach with strong safety guarantees. The skill is designed to be:
- **Portable:** copy to any agent host
- **Auditable:** every call produces a timestamped record
- **Cancellable:** pause or abort without losing state
- **Privacy-respecting:** masked phone numbers, hashed transcripts
- **Failure-safe:** ambiguous outcomes don't count as success

Thanks for reviewing. Happy to iterate based on feedback.

---

**End of PR template**
