# AddressSync — Scaling Roadmap

Target: **1–5M citizens · 100–500 agencies**, starting from the current
prototype, deployed first on **simple VMs** (docker-compose), with citizen
identity verification staying **mocked behind an abstracted eKYC interface**.

---

## 1. Load model — what "millions" actually means

| Metric | Estimate |
|---|---|
| Citizens | 1–5M accounts |
| Address updates | ~2 per citizen/year → ~28k/day average |
| Burst scenario (gov drive, relocation season) | 50–100k updates/hour (~15–30/s writes) |
| Fan-out per update | avg ~5 consented agencies → **150–300 webhook deliveries/sec peak** |
| Consent actions | rare per user; OTP logins are the spiky read path |

Conclusion: the volume is modest. The enemies are the prototype's
single-file database, its single-loop worker, and unpaginated demo endpoints —
not raw traffic.

## 2. Architecture evolution

### Stage A — first scale step (one beefy VM)

```
                 ┌──────────────────── VM #1 ────────────────────┐
Internet ──TLS──▶│ Caddy/Traefik                                 │
                 │   ├─ api     gunicorn -k UvicornWorker ×N     │
                 │   ├─ worker  outbox consumers ×M              │
                 │   ├─ Postgres  (WAL, tuned)                   │
                 │   └─ Redis      (OTP challenges, cache)       │
                 └───────────────────────────────────────────────┘
```

- SQLite is replaced by Postgres in a container; `DATABASE_URL` swap.
- API and worker become separate services so a slow agency webhook can never
  stall request handling.

### Stage B — two VMs + headroom

```
┌── VM #1: edge+api ──┐      ┌── VM #2: data ──────────────┐
│ LB/TLS, api ×N pods │─────▶│ Postgres (primary)          │
│ worker ×M           │      │ Redis                       │
└─────────────────────┘      │ nightly pg_dump + WAL ship  │
                             └─────────────────────────────┘
```

- Replicas of `api`/`worker` on VM #1; all state on VM #2 with backups.
- Point-in-time recovery via WAL archiving to object storage.

### Stage C — escape hatch (only when needed)

Managed Postgres (+PgBouncer), managed Redis, containers onto k8s/ECS with
HPA. Nothing in the app changes; only deployment does.

## 3. Phase roadmap (code touchpoints in brackets)

### Phase 1 — Data layer
- [ ] Swap SQLite → Postgres (`db.py`: drop `check_same_thread`, add pool size,
      `pool_pre_ping`); delete the runtime `ALTER TABLE` migration hack in
      `main.py`; introduce **Alembic** migrations as the single schema source.
- [ ] Indexes: `addresses(citizen_id, superseded_at)`,
      `consents(citizen_id, status)`, `consents(agency_id, handle_id)`,
      `events(status, next_attempt_at)`, `audit_logs(ts)` (exists).
- [ ] OTP challenges move to Redis with TTL (`auth.py`) instead of DB rows;
      DB keeps an audit record only. Add per-Aadhaar/IP rate limits.
- [ ] (optional laptop-test tweak) enable SQLite WAL + busy_timeout pragmas in
      `db.py` before running the threshold test in §8 — keeps the numbers
      honest until Postgres lands.

### Phase 2 — Outbox v2 (`events.py`)
Replace poll-everything/sequential-deliver with claim-batch semantics:

```python
# one statement, N workers can run concurrently without stealing work
claimed = db.execute(text("""
    UPDATE events SET status = 'in_flight', claimed_by = :me,
           claimed_at = now()
    WHERE id IN (
        SELECT id FROM events
        WHERE status = 'pending' AND next_attempt_at <= now()
        ORDER BY created_at
        FOR UPDATE SKIP LOCKED
        LIMIT :batch
    ) RETURNING id
"""))
# deliver batch concurrently (semaphore), then mark delivered/failed
```

- Per-agency concurrency caps + circuit breaker: after N consecutive failures
  pause that agency for T minutes (their endpoint is down, don't burn retries).
- Jittered exponential backoff (current fixed 5/15/45s causes retry storms).
- Dead-letter table after max attempts + admin replay endpoint.
- Idempotency contract stays: agencies dedupe on `X-Event-Id`; ordering per
  citizen is by address `version` (already in every payload).

### Phase 3 — API hardening
- [ ] JWT: RS256 keypair with rotation, 15-min access tokens + refresh tokens
      (`auth.py`); today it's one shared HS256 secret valid 12h.
- [ ] Agency API-key rotation (`key_version` column; accept N-1 during overlap).
- [ ] Pagination on every list endpoint; hard cap page sizes.
- [ ] CORS: explicit origins (never `*` + credentials); global + OTP rate
      limiting at the proxy.
- [ ] Gate `/demo/*`, dev-mode OTP-in-response, and seeded credentials behind
      `DEV_MODE=false` in production builds (`main.py`, `citizen.py`, `config.py`).

### Phase 4 — Ops on VMs
- [ ] compose healthchecks; systemd units or restart policies; log rotation.
- [ ] Prometheus + Grafana + Loki + node-exporter (all containers).
- [ ] Alerts: delivery lag p95 > 60s, per-agency failure rate > 5%,
      p95 API latency > 200ms, disk > 75%.
- [ ] Backups: nightly `pg_dump` + continuous WAL archiving; documented
      restore drill (restore actually tested quarterly).

### Phase 5 — Data lifecycle
- [ ] Monthly partitions for `events`, `audit_logs`; addresses history
      partitioned by year once >100M rows.
- [ ] Archival of delivered events (>90 days) to object storage.
- [ ] Erasure workflow: anonymize citizen PII while retaining audit integrity.

## 4. eKYC abstraction (identity stays mocked, swappable)

```python
class EkycProvider(Protocol):
    def request_otp(self, aadhaar_number: str) -> str: ...
    def verify(self, aadhaar_number: str, otp: str) -> EkycProfile: ...

class MockUidaiProvider:   # today's behaviour, dev_mode
classUidaiGatewayProvider: # future: real certs/gateway — routes untouched
```

`routes/citizen.py` depends only on the protocol; selection via settings.

## 5. Security & compliance checklist
- Encrypt `webhook_secret` / API-key hashes at rest (KMS or disk encryption).
- Audit log append-only (revoke write perms; consider hash-chaining).
- TLS everywhere; HSTS at the proxy.
- Secrets from environment/secret store, never baked into images.
- Retention policy published (events 90d hot, audit longer, addresses forever
  unless superseded+erasure requested).

## 6. Non-goals (explicitly deferred)
Multi-region active-active · Kafka/streaming fan-out (SKIP LOCKED handles our
peak for years) · real UIDAI certificate integration · consent expiry &
purpose-scoped data fields (product decision, not scale).

## 7. Service level objectives
| SLO | Target |
|---|---|
| API latency p95 | < 200 ms |
| Webhook delivery lag p95 | < 60 s under burst |
| Delivery failure alarm | > 5% for any agency over 15 min |
| Availability | single-VM: best effort; Stage B: 99.5% |

---

## 8. Laptop threshold test (this machine: i5-8265U, 8 threads, ~3.7GB free RAM)

Prove where the *prototype* breaks before scaling anything. Data volume was
never the constraint — concurrent writes are.

### Expected knees (from analysis)
| Workload | As-is SQLite | With WAL pragmas (applied) |
|---|---|---|
| Reads (pull, /me) | ~800–2,000 req/s | same |
| Writes (login/update) | ~50–150 tx/s | ~500–1,000+ tx/s |
| Deliveries | ~100–300/s (sequential worker) | unchanged — worker is the ceiling |

### Steps
```bash
# terminal 1 — server
cd backend && .venv/bin/uvicorn app.main:app --port 8000

# terminal 2 — seed citizens w/ confirmed consents + write token CSVs
cd backend && .venv/bin/python loadtest/seed_tokens.py --citizens 200 --agencies 5

# terminal 3 — step-load until the knee
k6 run -e BASE=http://127.0.0.1:8000 -e SCENARIO=mix loadtest/k6.js   # install: https://k6.io
# other scenarios: SCENARIO=login | update | pull
```

Ramp profile: start 10 VUs, +25 every 60s (override with `MAX_VU`).
k6 thresholds are wired to fail the run past the knee:
p95 > 500 ms · error rate > 1%.

**Knee criteria (any one trips):**
1. k6 threshold failure (latency/errors above)
2. `database is locked` appears in server logs
3. delivery lag degrades — check while load runs:

```sql
-- average delivery lag (ms) for events delivered in the last 10 min
SELECT AVG((julianday(delivered_at) - julianday(created_at)) * 86400000)
FROM events
WHERE status = 'delivered'
  AND created_at > datetime('now', '-10 minutes');
```
4. CPU pegged at 100% across cores while throughput stops climbing

Watch alongside: `htop`, `free -h`, server log tail.

**Reading results:** the last VU step that passes all criteria is your
laptop threshold. Expect the sequential webhook worker to be the first wall
under `SCENARIO=update`, and SQLite write locks under `SCENARIO=login` — both
exactly the bottlenecks Phases 1–2 remove.
