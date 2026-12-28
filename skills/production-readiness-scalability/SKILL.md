---
name: production-readiness-scalability
version: 2.0.0
description: >-
  Standalone 18-item production scalability checklist (Stages 2-3): job queues, idempotency, retries/backoff, object storage, stateless servers, horizontal scaling, load balancing, circuit breakers, autoscaling, read replicas, partitioning, backpressure, API gateway, WebSocket pub/sub, distributed locks, CQRS, sharding. Audits read-only first and warns against over-engineering.
---

# Scalability Checklist (18 Items)

> **Warning:** Do **NOT** add most of these to a small app or MVP. Over-engineering early wastes time and creates harder bugs. Introduce them only when real traffic, slow jobs, or business growth prove you need them.

---

## Stage 2 â€” Pre-Launch / Early Growth (Light, High-Value Patterns)

1. **Move heavy work to a job queue** *(Part 1 #21)* â€” Offload slow tasks (emails, PDFs, video/image processing, bulk imports) so API requests return fast.
   - *Check / Fix:* Push heavy tasks to a queue/worker with retries, timeouts, and failure logging.
2. **Use idempotency keys** *(Part 1 #25)* â€” Prevent duplicate charges, emails, or records when a client retries a timed-out POST request.
   - *Check / Fix:* Require/accept an `Idempotency-Key` header on payment/critical write endpoints and store results safely in DB/cache with TTL.
3. **Retry with exponential backoff** *(Part 3 #21)* â€” When a flaky external service fails transiently, retry with increasing delays + jitter instead of hammering it immediately.
   - *Check / Fix:* Retry **only** safe/idempotent calls, cap max attempts, and respect `Retry-After` headers.
4. **Store files in object storage** *(Part 3 #22)* â€” Save user uploads in S3/R2/GCS instead of local server disk so containers stay stateless and easy to scale.
   - *Check / Fix:* Stream uploads directly (or via pre-signed URLs) to object storage and store only metadata/keys in DB.

---

## Stage 3 â€” Scale / High Traffic (Add Only When Needed)

5. **Keep servers stateless** *(Part 1 #22)* â€” Store sessions, uploads, and caches in shared stores (Redis/DB/S3) instead of local RAM or disk so any server can handle any request.
   - *Check / Fix:* Remove in-memory session/file state that breaks when running 2+ instances.
6. **Implement horizontal scaling** *(Part 1 #20)* â€” Handle more traffic by running multiple app instances side by side instead of only buying one bigger machine.
   - *Check / Fix:* Ensure app is stateless, supports graceful shutdown, and runs cleanly across multiple containers/instances.
7. **Add load balancing** *(Part 1 #23)* â€” Spread incoming traffic evenly across healthy app instances and automatically skip crashed ones.
   - *Check / Fix:* Place a managed load balancer/reverse proxy in front using `/readyz` health checks.
8. **Implement circuit breakers** *(Part 1 #24)* â€” If a downstream API starts failing repeatedly, temporarily stop calling it so your app fails fast instead of piling up hung requests.
   - *Check / Fix:* Wrap flaky external calls in a circuit breaker with open/half-open/closed states and safe fallbacks.
9. **Add autoscaling** *(Part 3 #19)* â€” Automatically add instances during traffic spikes and scale back down when quiet to control cost.
   - *Check / Fix:* Set min/max replica rules based on CPU, memory, latency, or queue depth â€” with budget guardrails.
10. **Add database read replicas** *(Part 3 #20)* â€” Offload heavy read/reporting traffic to replicas so your primary write database stays fast.
    - *Check / Fix:* Route read-only queries to replicas while handling replication lag carefully (read-after-write goes to primary).
11. **Partition the big tables** *(Part 3 #23)* â€” Split massive tables (logs, events, orders by date/tenant) so indexes stay small and old partitions drop/archive fast.
    - *Check / Fix:* Partition only after real row counts/query plans justify it (consider archival first).
12. **Add backpressure** *(Part 3 #24)* â€” Slow down or reject excess incoming work when queues/workers are overloaded so the system stays alive instead of running out of memory.
    - *Check / Fix:* Bound queue sizes, enforce concurrency caps, and return `429`/`503` with `Retry-After` when saturated.
13. **Limit jobs running at once (Concurrency Limit)** *(Part 5 #11)* â€” Prevent background workers from opening too many DB connections or exhausting memory during a backlog spike.
    - *Check / Fix:* Configure explicit per-queue worker concurrency caps tuned to DB/API limits.
14. **Put an API gateway in front** *(Part 5 #13)* â€” Centralize auth, rate limiting, routing, TLS, logging, and request shaping across multiple backend services.
    - *Check / Fix:* Place a single managed or reverse-proxy gateway in front of internal services.
15. **Broadcast WebSocket messages** *(Part 5 #12)* â€” When running multiple servers, use pub/sub (e.g., Redis Pub/Sub) so real-time events reach users connected to *other* instances.
    - *Check / Fix:* Replace single-server in-memory socket maps with a shared pub/sub adapter.
16. **Add distributed locks** *(Part 5 #9)* â€” Ensure only one worker/instance runs a critical cron job or resource update at a time across multiple servers.
    - *Check / Fix:* Use DB advisory locks, Redis locks with lease TTLs, or unique DB constraints (prefer DB constraints where possible).
17. **Split reads and writes (CQRS)** *(Part 5 #8)* â€” Separate write models from optimized read models when complex high-scale read patterns clash with write logic.
    - *Check / Fix:* Apply only to specific bottlenecks (not the entire app) and handle eventual consistency explicitly.
18. **Shard my database** *(Part 5 #10)* â€” Split data across multiple independent databases when a single primary DB truly hits write/storage limits.
    - *Check / Fix:* Treat as a last resort after indexing, caching, read replicas, partitioning, and archival. Choose a shard key carefully to avoid hot shards and painful cross-shard joins.

---

## Standalone Workflow (Audit First, Fix Only After Approval)
1. **Audit (Read-Only):** Check every item for the chosen stage (default: Stage 1–2 for normal apps; Stage 3 only if requested or traffic justifies it). Report `PASS`, `MISSING`, `N/A`, or `DEFER`.
2. **Wait for Approval:** List prioritized `MISSING` items with why they matter and the proposed fix. Do **not** edit code, install packages, run migrations, or touch infra until the user approves.
3. **Fix & Verify:** Implement approved items cleanly using existing repo tools, run relevant checks/tests, and mark manual infra items as `UNVERIFIED (manual infra step)`.