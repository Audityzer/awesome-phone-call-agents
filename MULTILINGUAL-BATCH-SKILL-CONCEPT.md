# multilingual-batch-campaign
**A large-scale, language-aware phone-call batch runner for awareness campaigns, consent-first outreach, and scheduled group notifications.**

## What this skill does

Processes a CSV or JSON contact list (100+ recipients) and places per-contact CALL-E phone calls in the recipient's preferred language. Designed for:

- **Awareness campaigns** (product launches, policy changes, service alerts)
- **Consent-first outreach** (opt-in reminders, feedback collection, event RSVPs)
- **Multilingual group coordination** (team check-ins, family notifications, community alerts)

Every call is:
- **Consent-gated**: requires explicit per-run authorization
- **Language-aware**: routes to translated TTS voice and script
- **Individually idempotent**: tracks state per contact to prevent duplicate calls
- **Cancellable**: pause or stop the batch at any time with clean rollback

## Core design principles

1. **Safety first**: dry-run mode by default; real calls require explicit flag
2. **Transparency**: every contact sees its call status and outcome in the batch log
3. **Multilingual scalability**: one script template, N language variants
4. **Graceful degradation**: if one contact's call fails, the batch continues
5. **Human in the loop**: AI scripting is reviewed before batch launch; results are human-auditable

---

## Use cases

### Case 1: Event confirmation campaign (100 registrants, 5 languages)
```
Input:
- CSV with columns: email, phone (E.164), name, language (en/fr/es/de/pl), timezone
- Script template: "Hi {name}, confirming your attendance at [Event]. Press 1 for yes, 2 for no."
- Rate limit: 5 calls/minute
- Dry-run: preview first 3 calls

Output:
- Log: contact_id, phone, language, call_id, transcript_hash, result (yes/no/no_answer), timestamp
- No personal data in exports; only anonymized aggregates per language
```

### Case 2: Government service alert (multi-timezone, consent-first)
```
Input:
- 500 registrants from government service opt-in list
- Alert text (translated): "Service disruption notice: [Service] will be down [Time]. This is an automated call."
- Confirmation: press 1 to acknowledge
- Window: 3 business days to place all calls

Output:
- Batch summary: total placed, language breakdown, acknowledgement rate
- Per-contact ledger: immutable proof of delivery time + language + receipt
```

---

## Folder structure

```
skills/multilingual-batch-campaign/
├── SKILL.md                        (this file)
├── README.md                       (quick start)
├── references/
│   ├── safety.md                   (consent, privacy, cancellation)
│   ├── idempotency.md              (state tracking, duplicate prevention)
│   ├── language-templates.md       (script variants, TTS setup)
│   ├── rate-limiting.md            (throughput, backpressure)
│   └── batch-schema.md             (input/output formats, examples)
├── scripts/
│   ├── batch-runner.py             (main orchestrator)
│   ├── language-router.py          (detect language, route to TTS)
│   ├── state-manager.py            (track call per contact)
│   ├── idempotency-key.py          (derive stable keys)
│   ├── dry-run-preview.py          (safety gate before launch)
│   └── rollback.py                 (cancel batch, cleanup state)
├── assets/
│   ├── language-scripts/
│   │   ├── en-us.json              (English template)
│   │   ├── fr-fr.json              (French template)
│   │   ├── es-es.json              (Spanish template)
│   │   ├── de-de.json              (German template)
│   │   └── pl-pl.json              (Polish template)
│   ├── example-contacts.csv        (fictional test data)
│   └── example-batch-result.jsonl  (sample output)
└── tests/
    ├── test_batch_runner.py
    ├── test_language_router.py
    ├── test_idempotency.py
    └── fixtures/
        └── fictional_batch_*.json
```

---

## Input schema

### Contact list format (CSV or JSON)

**CSV (preferred for bulk imports):**
```csv
contact_id,email,phone,name,language,timezone,campaign_id,metadata
c001,alice@example.com,+15551234567,Alice,en,UTC-5,camp-event-2026,dept:eng
c002,bob@example.fr,+33123456789,Bob,fr,UTC+1,camp-event-2026,dept:sales
c003,carol@example.de,+491234567890,Carol,de,UTC+1,camp-event-2026,dept:eng
```

**JSON (for programmatic inputs):**
```json
[
  {
    "contact_id": "c001",
    "email": "alice@example.com",
    "phone": "+15551234567",
    "name": "Alice",
    "language": "en",
    "timezone": "UTC-5",
    "campaign_id": "camp-event-2026",
    "metadata": { "dept": "eng" }
  }
]
```

**Required fields:**
- `contact_id`: unique identifier (alphanumeric, no spaces)
- `phone`: strict E.164 format (leading +, country code, number)
- `language`: ISO 639-1 code (en, fr, es, de, pl, ...)
- `timezone`: IANA timezone (UTC, Europe/London, America/New_York, ...)

**Optional fields:**
- `name`, `email`: used in script personalization (masked in output)
- `campaign_id`: batch identifier for result aggregation
- `metadata`: JSON object for custom fields (never exposed in call scripts)

---

## Output schema

### Per-contact result (JSONL, one line per contact)

```json
{
  "contact_id": "c001",
  "phone_masked": "+1555****567",
  "language": "en",
  "campaign_id": "camp-event-2026",
  "call_id": "call_abc123xyz",
  "call_timestamp_utc": "2026-09-10T14:32:15Z",
  "call_timestamp_local": "2026-09-10T10:32:15-04:00",
  "tts_voice": "google-wavenet-a",
  "call_duration_seconds": 18,
  "result": "success",
  "disposition": "pressed_1_confirmed",
  "transcript_hash": "sha256:abc123...",
  "transcript_masked": "automated_call_confirmed_response",
  "confidence_score": 0.95,
  "retry_count": 0,
  "next_retry_time": null,
  "error_reason": null,
  "created_at": "2026-09-10T14:32:15Z",
  "updated_at": "2026-09-10T14:32:33Z"
}
```

**Result disposition values:**
- `pressed_1_confirmed` / `pressed_2_declined`: explicit choice
- `no_answer` / `busy` / `failed`: call did not complete
- `answering_machine` / `speech_recognized`: detected but uncertain
- `privacy_gate_blocked`: caller ID verification failed
- `rate_limit_defer`: contact will retry after delay
- `idempotency_skip`: call already placed for this contact this period

### Batch summary (JSON)

```json
{
  "batch_id": "batch_2026091001",
  "campaign_id": "camp-event-2026",
  "status": "completed",
  "created_at": "2026-09-10T14:00:00Z",
  "completed_at": "2026-09-10T15:45:30Z",
  "total_contacts": 100,
  "calls_placed": 95,
  "calls_pending": 2,
  "calls_deferred": 3,
  "summary_by_language": {
    "en": { "total": 40, "placed": 38, "success_rate": 0.95 },
    "fr": { "total": 30, "placed": 29, "success_rate": 0.93 },
    "es": { "total": 20, "placed": 20, "success_rate": 0.90 },
    "de": { "total": 10, "placed": 8, "success_rate": 0.80 }
  },
  "summary_by_disposition": {
    "pressed_1_confirmed": 62,
    "pressed_2_declined": 18,
    "no_answer": 10,
    "busy": 3,
    "failed": 2
  },
  "rate_limit_applied": "5_calls_per_minute",
  "estimated_completion": "2026-09-10T16:30:00Z",
  "cancellation_requested": false,
  "integrity_hash": "sha256:batch123...",
  "result_file_path": "/batches/batch_2026091001/results.jsonl",
  "result_file_hash": "sha256:results123..."
}
```

---

## Safety: consent, privacy, and cancellation

### Consent gating

Every batch requires:

1. **Explicit batch authorization** before first call:
   ```bash
   python3 -m batch_runner.cli \
     --contacts contacts.csv \
     --language-script assets/language-scripts/en-us.json \
     --mode dry-run \
     --auth-confirm-batch YES
   ```
   The `--auth-confirm-batch` token must be provided by a named human operator.

2. **Per-contact consent flag** (optional, if regulation requires):
   ```csv
   contact_id,phone,name,language,consent_given_at,consent_method
   c001,+15551234567,Alice,en,2026-09-01T10:00:00Z,web_form
   ```
   If included, calls are skipped for contacts without explicit `consent_given_at`.

3. **Fresh authorization per run** (not cached):
   Each batch execution requires a new `--auth-confirm-batch` token.

### Privacy handling

- **Phone numbers masked** in all output (`+1555****567`)
- **Names never logged** (used only in TTS render, then discarded)
- **Transcripts hashed, not stored**: only `transcript_hash` and `transcript_masked` appear in results
- **Metadata fields excluded** from call script (only `name`, `language`, `phone` used for routing)
- **Data retention**: results expire after 30 days unless explicitly retained

### Automated disclosure in script

Every call opens with:
```
"This is an automated phone call from [Campaign] on behalf of [Organization]. 
This is not a real person. Press 1 to continue, 2 to remove this number from future calls, or hang up."
```

This disclosure is **mandatory** and **not skippable**.

### Cancellation and rollback

**Pause the batch (in progress):**
```bash
curl -X POST http://localhost:5001/batches/batch_2026091001/pause \
  -H "Authorization: Bearer $AUTH_TOKEN"
```
- Calls in progress complete; no new calls are placed
- State is persisted; batch can resume later

**Cancel the batch (abort):**
```bash
curl -X POST http://localhost:5001/batches/batch_2026091001/cancel \
  -H "Authorization: Bearer $AUTH_TOKEN"
```
- All pending calls are marked `cancelled`
- Contacts who did not yet receive a call remain untouched (can retry in future batch)
- Result ledger is sealed and exported

**Rollback (undo state, rare emergency use):**
```bash
python3 scripts/rollback.py \
  --batch-id batch_2026091001 \
  --reason "false_start_retry" \
  --auth-admin-only YES
```
- Requires admin override
- Clears call history for the batch
- Used only for test rollbacks or legal disputes

---

## Dry-run mode (no real calls placed)

### Preview mode: show what would be called
```bash
python3 -m batch_runner.cli \
  --contacts example-contacts.csv \
  --language-script assets/language-scripts/en-us.json \
  --mode preview \
  --preview-count 3
```

Output: shows the first 3 contacts, the script rendered per language, and the call routing plan.

```
Preview: Batch would place 3 calls
───────────────────────────────────────────
Contact 1: c001 (Alice, en, +1555****567)
  TTS Voice: google-wavenet-a
  Script: "Hi Alice, this is an automated call..."
  Expected Duration: ~18 seconds
  Would respect rate limit: 5 calls/min

Contact 2: c002 (Bob, fr, +33****789)
  TTS Voice: google-wavenet-d-fr
  Script: "Bonjour Bob, ceci est un appel automatisé..."
  Expected Duration: ~20 seconds

Contact 3: c003 (Carol, de, +49****890)
  TTS Voice: google-wavenet-c-de
  Script: "Hallo Carol, dies ist ein automatisierter Anruf..."
  Expected Duration: ~22 seconds

No calls placed. Run with --mode live and --auth-confirm-batch to execute.
```

### Mock mode: simulate with fixtures
```bash
python3 -m batch_runner.cli \
  --contacts example-contacts.csv \
  --language-script assets/language-scripts/en-us.json \
  --mode mock \
  --mock-results-file fixtures/fictional_batch_results.json
```

Uses pre-recorded synthetic results (no API calls, no TTS rendering).

---

## Setup and usage

### Prerequisites

- Python 3.9+
- CALL-E API key (if running live)
- Google Cloud TTS credentials (or compatible TTS provider)
- `pip install -r requirements.txt`

### 1. Dry-run (no credentials needed)
```bash
cd skills/multilingual-batch-campaign

# Install
pip install -r requirements.txt

# Preview the first 3 contacts
python3 -m batch_runner.cli \
  --contacts assets/example-contacts.csv \
  --language-script assets/language-scripts/en-us.json \
  --mode preview \
  --preview-count 3
```

### 2. Mock run (test with synthetic data)
```bash
python3 -m batch_runner.cli \
  --contacts assets/example-contacts.csv \
  --language-script assets/language-scripts/en-us.json \
  --mode mock
```

### 3. Live run (requires credentials and confirmation)
```bash
# Set credentials
export CALLE_API_KEY="sk_test_..."
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/gcloud-credentials.json"

# Generate auth token
AUTH_TOKEN=$(python3 scripts/auth-token.py --operator-name alice@example.com)

# Launch batch
python3 -m batch_runner.cli \
  --contacts my-contacts.csv \
  --language-script assets/language-scripts/en-us.json \
  --mode live \
  --rate-limit 5 \
  --auth-confirm-batch $AUTH_TOKEN \
  --output-dir /data/batch-results
```

### 4. Monitor progress (real-time dashboard)
See **apps/typescript/multilingual-batch-dashboard/** for a React + MUI dashboard that streams batch progress.

---

## Testing

### Unit tests
```bash
python3 -m pytest tests/test_batch_runner.py -v
python3 -m pytest tests/test_language_router.py -v
python3 -m pytest tests/test_idempotency.py -v
```

### Integration test (mock, no live calls)
```bash
python3 -m pytest tests/ --mode mock
```

### E2E test (requires CALL-E and TTS credentials)
```bash
CALLE_API_KEY=$KEY python3 -m pytest tests/ --mode live --slow
```

---

## Related resources

- [`multilingual-batch-dashboard`](../../apps/typescript/multilingual-batch-dashboard/) — React + MUI monitoring UI
- [`batch-schema.md`](references/batch-schema.md) — detailed input/output specs
- [`safety.md`](references/safety.md) — consent, privacy, cancellation procedures
- [`rate-limiting.md`](references/rate-limiting.md) — throughput tuning and backpressure
- [`language-templates.md`](references/language-templates.md) — TTS setup per language

---

**End of SKILL.md**
