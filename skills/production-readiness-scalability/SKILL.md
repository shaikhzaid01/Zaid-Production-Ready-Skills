---
name: production-readiness-scalability
version: 3.1.0
description: >-
  Standalone 29-item production scalability checklist (Parts 1-8, Stages 2-3): job queues, worker autoscaling, idempotency, retries/backoff, object storage, API versioning, version column (optimistic locking), DB UNIQUE rules, read-your-writes, load shedding, stateless servers, horizontal scaling, load balancing, circuit breakers, autoscaling, read replicas, partitioning, backpressure, API gateway, WebSocket pub/sub, distributed locks, CQRS, sharding, transactional outbox, saga pattern, request coalescing, CDC, BFF. Audits read-only first and warns against over-engineering.
---

# Scalability Checklist (29 Items)

> **Warning:** Do **NOT** add most of these to a small app or MVP. Over-engineering early wastes time and creates harder bugs. Introduce them only when real traffic, slow jobs, or business growth prove you need them.

---

## Stage 2 — Pre-Launch / Early Growth (Light, High-Value Patterns)

1. **Move heavy work to a job queue** *(Part 1 #21)* — Offload slow tasks (emails, PDFs, video/image processing, bulk imports) so API requests return fast.
   - *Check / Fix:* Push heavy tasks to a queue/worker with retries, timeouts, and failure logging.
2. **Use idempotency keys** *(Part 1 #25)* — Prevent duplicate charges, emails, or records when a client retries a timed-out POST request.
   - *Check / Fix:* Require/accept an `Idempotency-Key` header on payment/critical write endpoints and store results safely in DB/cache with TTL.
3. **Retry with exponential backoff** *(Part 3 #21)* — When a flaky external service fails transiently, retry with increasing delays + jitter instead of hammering it immediately.
   - *Check / Fix:* Retry **only** safe/idempotent calls, cap max attempts, and respect `Retry-After` headers.
4. **Store files in object storage** *(Part 3 #22)* — Save user uploads in S3/R2/GCS instead of local server disk so containers stay stateless and easy to scale.
   - *Check / Fix:* Stream uploads directly (or via pre-signed URLs) to object storage and store only metadata/keys in DB.
5. **Add API versioning** *(Part 6 #9)* — Let old mobile/web clients keep working while you evolve API responses without sudden breaking changes.
   - *Check / Fix:* Namespace public endpoints (e.g., `/api/v1/...` or version header) and document deprecation timelines before removing old fields.
6. **Add a version column (Optimistic Locking)** *(Part 7 #5)* — Stop two users or jobs editing the same record simultaneously from silently overwriting each other's changes.
   - *Check / Fix:* Add an integer `version` column, include `WHERE version = $expected` on updates (incrementing by 1), and return `409 Conflict` when zero rows update.
7. **Add UNIQUE rules in my database** *(Part 8 #4)* — Enforce uniqueness directly in the database (e.g., one seat per booking, one email per user) instead of relying only on app-level `if exists` checks that fail under concurrent requests.
   - *Check / Fix:* **First check for and clean up existing duplicate rows** (otherwise the migration will fail), then add a DB `UNIQUE` constraint/index and map duplicate-key errors (`23505` / `1062`) to `409 Conflict`.

---

## Stage 3 — Scale / High Traffic (Add Only When Needed)

8. **Keep servers stateless** *(Part 1 #22)* — Store sessions, uploads, and caches in shared stores (Redis/DB/S3) instead of local RAM or disk so any server can handle any request.
   - *Check / Fix:* Remove in-memory session/file state that breaks when running 2+ instances.
9. **Implement horizontal scaling** *(Part 1 #20)* — Handle more traffic by running multiple app instances side by side instead of only buying one bigger machine.
   - *Check / Fix:* Ensure app is stateless, supports graceful shutdown, and runs cleanly across multiple containers/instances.
10. **Add load balancing** *(Part 1 #23)* — Spread incoming traffic evenly across healthy app instances and automatically skip crashed ones.
   - *Check / Fix:* Place a managed load balancer/reverse proxy in front using `/readyz` health checks.
11. **Implement circuit breakers** *(Part 1 #24)* — If a downstream API starts failing repeatedly, temporarily stop calling it so your app fails fast instead of piling up hung requests.
   - *Check / Fix:* Wrap flaky external calls in a circuit breaker with open/half-open/closed states and safe fallbacks.
12. **Add autoscaling** *(Part 3 #19)* — Automatically add instances during traffic spikes and scale back down when quiet to control cost.
    - *Check / Fix:* Set min/max replica rules based on CPU, memory, latency, or queue depth — with budget guardrails.
13. **Add database read replicas** *(Part 3 #20)* — Offload heavy read/reporting traffic to replicas so your primary write database stays fast.
    - *Check / Fix:* Route read-only queries to replicas while handling replication lag carefully (read-after-write goes to primary).
14. **Partition the big tables** *(Part 3 #23)* — Split massive tables (logs, events, orders by date/tenant) so indexes stay small and old partitions drop/archive fast.
    - *Check / Fix:* Partition only after real row counts/query plans justify it (consider archival first).
15. **Add backpressure** *(Part 3 #24)* — Slow down or reject excess incoming work when queues/workers are overloaded so the system stays alive instead of running out of memory.
    - *Check / Fix:* Bound queue sizes, enforce concurrency caps, and return `429`/`503` with `Retry-After` when saturated.
16. **Limit jobs running at once (Concurrency Limit)** *(Part 5 #11)* — Prevent background workers from opening too many DB connections or exhausting memory during a backlog spike.
    - *Check / Fix:* Configure explicit per-queue worker concurrency caps tuned to DB/API limits.
17. **Put an API gateway in front** *(Part 5 #13)* — Centralize auth, rate limiting, routing, TLS, logging, and request shaping across multiple backend services.
    - *Check / Fix:* Place a single managed or reverse-proxy gateway in front of internal services.
18. **Broadcast WebSocket messages** *(Part 5 #12)* — When running multiple servers, use pub/sub (e.g., Redis Pub/Sub) so real-time events reach users connected to *other* instances.
    - *Check / Fix:* Replace single-server in-memory socket maps with a shared pub/sub adapter.
19. **Add distributed locks** *(Part 5 #9)* — Ensure only one worker/instance runs a critical cron job or resource update at a time across multiple servers.
    - *Check / Fix:* Use DB advisory locks, Redis locks with lease TTLs, or unique DB constraints (prefer DB constraints where possible).
20. **Split reads and writes (CQRS)** *(Part 5 #8)* — Separate write models from optimized read models when complex high-scale read patterns clash with write logic.
    - *Check / Fix:* Apply only to specific bottlenecks (not the entire app) and handle eventual consistency explicitly.
21. **Shard my database** *(Part 5 #10)* — Split data across multiple independent databases when a single primary DB truly hits write/storage limits.
    - *Check / Fix:* Treat as a last resort after indexing, caching, read replicas, partitioning, and archival. Choose a shard key carefully to avoid hot shards and painful cross-shard joins.
22. **Add a transactional outbox** *(Part 6 #7)* — Save domain events in an `outbox` DB table inside the same transaction as your data change, then relay them reliably to your queue/broker so no events get lost on crashes.
    - *Check / Fix:* Write business row + outbox row atomically and publish via a relay worker with idempotent consumers.
23. **Use the saga pattern** *(Part 6 #8)* — Coordinate multi-step workflows across separate services by defining compensating undo steps when a later step fails.
    - *Check / Fix:* Avoid for single-DB apps (use normal DB transactions). For distributed services, model explicit state transitions and idempotent compensations.
24. **Merge identical requests (Request Coalescing)** *(Part 6 #10)* — Combine concurrent identical expensive reads on the server (singleflight) so only one DB/API call runs and all waiting callers share the result.
    - *Check / Fix:* Wrap hot cache-miss or upstream-fetch paths with a keyed in-flight map/singleflight helper.
25. **Set up CDC on my database** *(Part 6 #11)* — Change Data Capture streams committed DB row changes to search indexes, caches, or analytics pipelines without fragile dual-writes.
    - *Check / Fix:* Stream WAL/binlog events (e.g., Debezium) only when downstream sync complexity justifies operating the pipeline.
26. **Add a BFF for web and mobile** *(Part 6 #12)* — A Backend-for-Frontend tailors payloads and aggregation separately for web and mobile clients to cut over-fetching and round-trips.
    - *Check / Fix:* Introduce only when client teams/payload needs truly diverge; keep core business rules in shared backend services.
27. **Add workers when the queue grows** *(Part 7 #4)* — Automatically scale background worker count up during job spikes and back down when idle so tasks do not pile up.
    - *Check / Fix:* Only needed if you use a background job queue; autoscale workers on queue depth and oldest-job age with strict min/max limits.
28. **Add read-your-writes** *(Part 7 #6)* — Ensure a user immediately sees the change they just saved instead of stale data from a lagging database replica.
    - *Check / Fix:* Only needed if you use DB read replicas; route reads to the primary DB for a short window after a user's write (or wait for replica LSN).
29. **Add load shedding** *(Part 8 #3)* — During real traffic spikes, intentionally drop or pause non-critical work (ads, likes, recommendations, heavy previews) so checkout, payments, and core flows stay alive.
    - *Check / Fix:* Only needed when real traffic spikes hit; classify endpoints by criticality and shed low-priority routes/jobs first when CPU, queue lag, or latency crosses a threshold.

---

## Deep Verification Rules (Scalability Red Flags & Proof)
- **Do NOT rush:** Check items in small batches (5–8 items per batch). Always distinguish **real current blockers** from **future over-engineering**.
- **Concrete checks to run (read-only):**
  - Search for **in-memory state** that breaks multi-instance scaling (RAM sessions, local `uploads/` writes, local cron jobs without locks, in-memory WebSocket maps).
  - Check **critical writes & payments** for missing `Idempotency-Key`, missing DB transactions, and concurrent edit overwrite risk (missing `version` column / optimistic locking).
  - Check **slow tasks inside HTTP requests** (emails, PDFs, imports, media processing) that belong in a queue.
  - Check **external retries** for missing backoff/jitter, non-idempotent retries, or missing concurrency caps.
  - **Honesty on Stage 3:** Do **not** recommend CQRS, sharding, CDC, saga, transactional outbox, or BFF unless you cite concrete evidence of current traffic, data size, or service count requiring it — mark `DEFER` with a 1-line reason.
- **Evidence Gate (5 statuses):**
  - `PASS` requires exact `file:line`, architecture config, or queue/DB check.
  - `MISSING` = confirmed scaling risk for the selected stage.
  - `UNVERIFIED` = cannot verify cloud scaling/replicas/load balancer/LB health probes from code alone.
  - `N/A` / `DEFER` = genuinely not applicable or premature for current app size.

## Standalone Workflow (Audit First, Fix Only After Approval)
1. **Audit (Read-Only):** Work thoroughly in batches through the selected stage (default: Stage 2 light patterns; Stage 3 only if requested or justified by real traffic). Auto-continue through all batches without waiting for the user to say "next".
2. **Report Practical Findings:** Include `PASS` (with proof), `MISSING`, `UNVERIFIED` (with reason), `N/A`/`DEFER`, and a **Top 5 Practical Scalability Improvements** list (exact file/flow + bottleneck + concrete before/after fix).
3. **Wait for Approval:** Do **not** edit code, install packages, run migrations, or touch infra until the user approves.
4. **Fix & Verify:** Implement approved fixes cleanly, verify with relevant tests/checks, and mark manual infra items as `UNVERIFIED (manual infra step)`.
