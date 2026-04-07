# Trust Signals Pipeline — Founder Assessment

Welcome to the Unshared Labs founder assessment. This exercise evaluates your ability to design, build, and reason about a **trust-signals pipeline** — the kind of system that powers account-sharing detection without revealing our proprietary detection engine.

**Time budget:** 4–6 hours of focused work. We value clarity and tradeoff reasoning over feature completeness.

---

## Context

A SaaS publisher wants to detect when a single paid account is being shared by multiple people. They will send **session events** from their backend to your service. Your job is to:

1. **Ingest** those events reliably.
2. **Aggregate** signals (distinct sessions, devices, IP prefixes) per account.
3. **Compute a risk score** using a transparent heuristic you design.
4. **Offer a step-up challenge flow** (OTP via email) for high-risk sessions.
5. **Protect your own API** from abuse (rate limiting).

---

## Part 1 — API Design (Required)

Design and document a REST API that covers:

| Endpoint | Purpose |
|----------|---------|
| `POST /v1/events` | Ingest a batch of session events |
| `GET /v1/accounts/{account_id}/signals` | Return aggregated signals for an account |
| `GET /v1/accounts/{account_id}/risk` | Return computed risk score + breakdown |
| `POST /v1/challenge` | Request an OTP challenge for a session |
| `POST /v1/challenge/verify` | Verify the OTP code |

Your OpenAPI spec should live in `openapi/trust-signals.yaml`. Include:

- Request/response schemas with examples
- Error responses (400, 401, 429, 500)
- `X-API-Key` header authentication
- `Idempotency-Key` header for `POST /v1/events`
- Rate-limit headers (`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `Retry-After`)

---

## Part 2 — Ingest & Aggregation (Required)

Implement the ingest endpoint and aggregation logic.

### Event Schema

Each event in a batch looks like:

```json
{
  "event_id": "evt_abc123",
  "account_id": "user_42",
  "session_id": "sess_xyz",
  "timestamp": "2026-04-01T10:15:00Z",
  "client": {
    "surface": "publisher_backend",
    "sdk_version": "1.2.0"
  },
  "device": {
    "fingerprint": "fp_aabbcc",
    "screen": "1920x1080",
    "timezone": "America/New_York",
    "locale": "en-US"
  },
  "network": {
    "ip": "203.0.113.42"
  }
}
```

### Requirements

- **Idempotency:** Duplicate `event_id` values must be ignored (not double-counted).
- **Out-of-order tolerance:** Events may arrive out of timestamp order.
- **Batch size:** Accept up to 100 events per request.
- **Storage:** In-memory is acceptable for this exercise.

### Aggregation

For each `account_id`, compute and store:

- `event_count` — total events received
- `distinct_sessions` — unique `session_id` values
- `distinct_fingerprints` — unique `device.fingerprint` values
- `distinct_screens` — unique `device.screen` values
- `distinct_ip_prefixes` — unique /24 prefixes (e.g., `203.0.113.0/24`)
- `first_seen` / `last_seen` timestamps

---

## Part 3 — Risk Scoring (Required)

Design a **transparent** risk-scoring heuristic. The score should be a float in `[0.0, 1.0]` where:

- `0.0` = no sharing signals
- `1.0` = strong sharing signals

Your heuristic must be explainable — document the formula and weights in your `DESIGN.md`.

**Example factors:**

- Multiple distinct fingerprints → higher risk
- Multiple /24 IP prefixes → higher risk
- Many sessions in a short time window → higher risk

The `/v1/accounts/{account_id}/risk` endpoint should return:

```json
{
  "account_id": "user_42",
  "risk_score": 0.72,
  "breakdown": {
    "fingerprint_factor": 0.3,
    "ip_factor": 0.25,
    "session_velocity_factor": 0.17
  },
  "recommendation": "challenge"
}
```

---

## Part 4 — Challenge Flow (Required)

Implement a step-up verification flow:

1. `POST /v1/challenge` — Generate a 6-digit OTP, associate it with `account_id` + `session_id`, return a `challenge_id`.
2. `POST /v1/challenge/verify` — Accept `challenge_id` + `code`, return success/failure.

### Security Requirements

- OTP expires after 5 minutes.
- Max 3 verification attempts per challenge.
- After 3 failures, the challenge is invalidated.
- Codes must not be predictable (use cryptographically secure randomness).

**Note:** You do not need to actually send emails. Just log the OTP to stdout or return it in the response for testing purposes.

---

## Part 5 — Self-Protection (Required)

Your API must protect itself from abuse:

- **Rate limiting:** 100 requests/minute per API key for ingest, 20 requests/minute for challenge endpoints.
- **429 responses:** Include `Retry-After` header.
- **Graceful degradation:** Document how your service behaves under load.

---

## Fixture Data

We provide synthetic event data in `data/`:

| File | Description |
|------|-------------|
| `events-normal.jsonl` | Clean traffic from a single user |
| `events-sharing.jsonl` | Obvious sharing pattern (multiple IPs, devices) |
| `events-ambiguous.jsonl` | Edge case — could be VPN, travel, or sharing |
| `events-chaos.jsonl` | Duplicates, out-of-order, gaps |

Use these to test your implementation and demonstrate correctness.

---

## Deliverables

```
your-submission/
├── openapi/
│   └── trust-signals.yaml      # Your API specification
├── src/                        # Your implementation (any language)
├── tests/                      # Unit/integration tests
├── scripts/
│   └── run-fixtures.sh         # Script to load fixtures and show results
├── DESIGN.md                   # Architecture, tradeoffs, risk formula
├── README.md                   # How to run your solution
└── docker-compose.yml          # (Optional) If you use containers
```

### DESIGN.md Must Include

1. **Architecture overview** — How components fit together
2. **Risk scoring formula** — Exact weights and rationale
3. **Security considerations** — OTP security, API key handling, rate limiting
4. **Tradeoffs** — What you'd do differently with more time
5. **Failure modes** — What happens when things go wrong

---

## Written Questions

Answer these in `questions/answers.md` (see `questions/written-questions.md` for the full prompts):

1. **False positives:** A legitimate user triggers a high risk score. How do you handle this?
2. **Adversarial evasion:** An attacker knows your scoring formula. How do they evade detection? How do you adapt?
3. **Scale:** Your service now handles 10,000 events/second. What changes?

---

## Evaluation Criteria

| Area | Weight | What We Look For |
|------|--------|------------------|
| API Design | 20% | Clean contracts, proper HTTP semantics, good error handling |
| Implementation | 25% | Correctness, idempotency, edge case handling |
| Risk Scoring | 20% | Thoughtful heuristic, explainable, handles ambiguity |
| Security | 15% | OTP flow, rate limiting, no obvious vulnerabilities |
| Communication | 20% | Clear DESIGN.md, good README, thoughtful answers |

---

## Rules

- **Language:** Your choice. We use Node.js, Go, and Python internally.
- **Dependencies:** Use whatever libraries you need. Document them.
- **AI tools:** You may use AI assistants. We care about your judgment and communication, not whether you typed every character.
- **Questions:** If something is ambiguous, state your assumptions and proceed.

---

## What We're Really Looking For

This isn't just a coding test. We want to see:

- **Systems thinking:** How do the pieces fit together?
- **Security mindset:** What could go wrong?
- **Product sense:** What tradeoffs matter for real users?
- **Communication:** Can you explain your decisions clearly?

Good luck. We look forward to reviewing your work.
