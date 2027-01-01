---
name: production-readiness-reliability
version: 3.1.0
description: >-
  Standalone 41-item production reliability checklist (Parts 1-8, Stages 1-3): backups, point-in-time recovery (PITR), timeouts, startup key validation, request deadlines, structured logging, tracing, error tracking, health checks, staging, feature flags, graceful shutdown, graceful degradation, expand-contract migrations, queue lag monitoring, DLQ, alerts, smoke tests, contract/load/chaos tests, synthetic monitoring, DR drills, nightly reconciliation, SLO, blue-green, RTO/RPO. Audits read-only first and asks permission before fixing.
---

# Reliability Checklist (41 Items)

Add **backups and timeouts** on Day 1. Add observability, health checks, and staging before launch. Add multi-region, event streaming, synthetic checks, DR drills, and chaos testing only when uptime SLAs justify them.

---

## Stage 1 — MVP / Day 1 (Survival Basics)

1. **Add automated backups** *(Part 1 #26)* — Protect against accidental deletes, bad migrations, or outages. Untested backups do not count.
   - *Check / Fix:* Schedule daily automated DB/storage backups off-site, set retention, and test restoring to a separate test DB.
2. **Set API timeouts** *(Part 1 #29)* — Never let outgoing HTTP or DB calls hang forever and freeze your app.
   - *Check / Fix:* Configure explicit connect + read timeouts on every HTTP client, webhook sender, and external SDK call.
3. **Check all my keys at startup** *(Part 8 #6)* — Validate that every required environment variable, API key, and DB URL is present and valid when the app boots so misconfigured deploys fail fast instead of crashing mid-request.
   - *Check / Fix:* Parse and validate `process.env`/settings at startup with a strict schema (e.g., Zod/Envalid/Pydantic) and exit immediately with the missing key name (never log secret values).

---

## Stage 2 — Pre-Launch (Know When Things Break)

4. **Implement structured logging** *(Part 1 #27)* — Write JSON logs with consistent fields (timestamp, level, request ID, route, error code) so searching bugs is fast.
   - *Check / Fix:* Replace bare `console.log`/`print` with a structured logger and redact tokens, passwords, and PII.
5. **Add integration tests** *(Part 1 #30)* — Verify real user flows (auth, DB writes, API validation, errors) work together, not just isolated functions.
   - *Check / Fix:* Add focused integration tests for critical flows and run them in CI before deploy.
6. **Implement automated rollbacks** *(Part 1 #31)* — If a new release breaks production, revert quickly instead of scrambling manually.
   - *Check / Fix:* Configure deploy pipeline health checks and one-click/auto rollback to the previous working artifact (note: DB down migrations are not always lossless).
7. **Add error tracking** *(Part 2 #13)* — Catch production crashes with full stack traces and release versions before users complain.
   - *Check / Fix:* Integrate Sentry/Bugsnag/equivalent with source maps, environment tags, and sensitive-field scrubbing.
8. **Add feature flags** *(Part 2 #14)* — Turn risky features on/off instantly without redeploying the entire app.
   - *Check / Fix:* Gate major new features behind server-backed or env-configured flags with safe defaults.
9. **Add health checks** *(Part 2 #15)* — Give load balancers and monitors a quick endpoint to verify the app (and critical DB/cache) is alive.
   - *Check / Fix:* Expose `/healthz` (liveness) and `/readyz` (readiness checking DB/cache connectivity) without leaking internal secrets.
10. **Set up a staging site** *(Part 2 #16)* — Test releases and migrations in a production-like environment before touching real users.
    - *Check / Fix:* Create a separate staging environment with isolated DB, test keys, and anonymized/fake data (never real prod dumps).
11. **Add graceful shutdown** *(Part 3 #25)* — On deploy or restart, finish in-flight requests and close DB connections cleanly instead of dropping users.
    - *Check / Fix:* Handle `SIGTERM`/`SIGINT` to stop accepting new traffic, drain active requests with a deadline, then close pools.
12. **Add React error boundaries** *(Part 3 #26)* — Prevent one broken UI widget from crashing the entire frontend into a blank screen.
    - *Check / Fix:* Wrap app routes/sections in Error Boundary components showing a friendly fallback + retry button and logging the error.
13. **Add a dead-letter queue (DLQ)** *(Part 3 #27)* — Save permanently failed background jobs for inspection and replay instead of silently losing them.
    - *Check / Fix:* Configure max retry attempts, route exhausted jobs to a DLQ, and alert when DLQ count grows.
14. **Add uptime alerts** *(Part 3 #28)* — Get notified immediately when the site goes down or error rates spike.
    - *Check / Fix:* Set external uptime monitors hitting `/healthz` with alert notifications (email/Slack/SMS).
15. **Version database migrations** *(Part 3 #29)* — Track every schema change in Git so staging and production stay in sync and reproducible.
    - *Check / Fix:* Use numbered migration files through the framework's migration tool; never edit old applied migrations manually.
16. **Add API contract tests** *(Part 5 #16)* — Ensure backend response changes do not silently break frontend, mobile apps, or external partners.
    - *Check / Fix:* Validate API responses against OpenAPI/JSON Schema/consumer contract tests in CI.
17. **Add graceful degradation** *(Part 6 #13)* — Keep core flows working when a non-critical dependency (recommendations, search suggestions, analytics) goes down.
    - *Check / Fix:* Define safe fallbacks (cached data, simplified UI, or hidden optional widget) instead of failing the whole page.
18. **Use expand-contract migrations** *(Part 6 #14)* — Perform breaking schema changes with zero downtime across rolling deployments.
    - *Check / Fix:* Step 1: add new nullable column/table (expand). Step 2: backfill and switch code to read/write new schema. Step 3: drop old column later (contract).
19. **Monitor queue age and lag** *(Part 6 #17)* — Queue count alone hides stuck workers; the age of the oldest pending job tells you if users are actually waiting.
    - *Check / Fix:* Export oldest-job-age / consumer-lag metrics per queue and alert before delays breach SLAs.
20. **Turn on point-in-time recovery (PITR)** *(Part 7 #7)* — Restore your database to any exact second before an accidental `DELETE` or bad migration by continuously saving DB transaction logs/WAL.
    - *Check / Fix:* Enable PITR early on your managed DB/backup tool — turning it on later cannot recover older data — and verify retention window.
21. **Add request deadlines** *(Part 7 #8)* — Stop wasted DB queries and downstream calls once the original client request has already timed out or disconnected.
    - *Check / Fix:* Propagate an end-to-end deadline/cancellation token (e.g., `AbortSignal` / `context.Context` / remaining-time header) through every layer.
22. **Run smoke tests on every update** *(Part 8 #5)* — Automatically verify critical paths (home page, login, `/healthz`, core API) right after every deploy before marking the release live.
    - *Check / Fix:* Add a post-deploy smoke test step in CI/CD (and trigger rollback if any core check fails).

---

## Stage 3 — Scale / Enterprise Reliability

23. **Add OpenTelemetry tracing** *(Part 1 #28)* — Trace a single request across API, queue, DB, and microservices to pinpoint slow or failing steps.
    - *Check / Fix:* Instrument app with OpenTelemetry SDK exporting traces to your observability backend.
24. **Monitor p95 API latency** *(Part 1 #32)* — Averages hide slow experiences; p95 shows what the slowest 5% of real requests feel like.
    - *Check / Fix:* Track p50/p95/p99 latency per route and alert on sustained regressions.
25. **Load test my app** *(Part 3 #30)* — Discover breaking points, memory leaks, and DB bottlenecks before a traffic spike does.
    - *Check / Fix:* Run scripted load tests (e.g., k6/Artillery) against staging using realistic traffic patterns.
26. **Run my app in many regions** *(Part 4 #12)* — Keep serving users from a healthy region if an entire cloud region goes down.
    - *Check / Fix:* Deploy active-passive or active-active regions with DNS failover and replicated data (beware latency/consistency tradeoffs).
27. **Set a limit for each customer** *(Part 4 #13)* — Stop one noisy tenant from starving resources for all other customers.
    - *Check / Fix:* Apply per-tenant quotas for API calls, storage, and background jobs.
28. **Prevent cache stampedes** *(Part 4 #14)* — When a hot cache key expires, avoid hundreds of requests hitting the DB at the exact same moment.
    - *Check / Fix:* Use singleflight/request coalescing, short random TTL jitter, or stale-while-revalidate.
29. **Give background jobs a priority** *(Part 4 #15)* — Urgent tasks (OTP emails, payment confirmations) must not wait behind slow bulk exports.
    - *Check / Fix:* Separate queues by priority (`high`, `default`, `low`) with dedicated worker allocations.
30. **Add event streaming** *(Part 4 #16)* — Decouple high-volume services using durable event streams (e.g., Kafka/Redpanda/NATS).
    - *Check / Fix:* Publish immutable domain events with schema versioning and idempotent consumers.
31. **Archive old data automatically** *(Part 4 #17)* — Keep main tables fast and backup sizes manageable by moving cold historical rows to archive storage.
    - *Check / Fix:* Schedule batched archival jobs (with retention/compliance checks) moving old rows to cold tables or object storage.
32. **Add service discovery** *(Part 4 #18)* — Let dynamic microservices locate each other without hardcoded IPs.
    - *Check / Fix:* Use platform DNS/Kubernetes Services or a service registry with active health checks.
33. **Give each job its own pool** *(Part 4 #19)* — Isolate heavy jobs so one stuck report job does not block critical workers.
    - *Check / Fix:* Configure separate worker pools/concurrency limits per job class (bulkhead pattern).
34. **Use materialized views** *(Part 4 #20)* — Pre-compute expensive dashboard/analytics queries instead of recalculating them on every page load.
    - *Check / Fix:* Create DB materialized views with scheduled/incremental refresh and indexes.
35. **Set an SLO and an error budget** *(Part 5 #14)* — Define measurable uptime/latency targets (e.g., 99.9%) and pause risky launches when the error budget runs out.
    - *Check / Fix:* Document SLIs/SLOs and add dashboards tracking burn rate.
36. **Run chaos tests** *(Part 5 #15)* — Intentionally simulate crashes, slow dependencies, or packet drops to prove recovery works.
    - *Check / Fix:* Run controlled failure experiments in staging (later carefully in prod) and verify alerts/fallbacks fire.
37. **Use blue-green deployment** *(Part 5 #17)* — Ship the new version alongside the old one, verify it, then switch traffic instantly for zero-downtime releases and fast rollback.
    - *Check / Fix:* Provision parallel environments behind your load balancer/router with automated smoke checks before cutover.
38. **Set my RTO and RPO** *(Part 5 #18)* — Define maximum acceptable downtime (**RTO**) and maximum acceptable data loss (**RPO**) so backup/recovery design matches business needs.
    - *Check / Fix:* Document RTO/RPO targets and verify restore drills actually hit both numbers.
39. **Add synthetic monitoring** *(Part 6 #15)* — Catch broken user flows before customers do by running automated checks (login, search, checkout) every few minutes from outside your network.
    - *Check / Fix:* Schedule Playwright/API probes hitting critical journeys with a dedicated test account and alert on failures.
40. **Run disaster recovery drills** *(Part 6 #16)* — Regularly rehearse full backup restores and failover steps so recovery actually works under pressure.
    - *Check / Fix:* Restore latest backup to an isolated environment quarterly, measure actual RTO/RPO, and fix runbook gaps.
41. **Reconcile data every night** *(Part 6 #18)* — Detect silent drift between your database, payment provider, wallets, search index, or synced services.
    - *Check / Fix:* Run a scheduled read-only audit job comparing totals/statuses across sources and alerting on any mismatch (never auto-mutate money silently).

---

## Deep Verification Rules (Reliability Red Flags & Proof)
- **Do NOT rush:** Check items in small batches (5–8 items per batch). Finish every applicable item before producing the final summary.
- **Inspect real failure paths, not just happy paths:** Look for outgoing HTTP/SDK calls with **no timeout**, empty/swallowed `catch` blocks, missing `SIGTERM`/`SIGINT` shutdown, missing error boundaries on frontend routes, destructive migrations (no expand-contract), missing retry caps / DLQ configs, and unlogged critical failures.
- **Honest infra boundary:** Never claim backups, PITR, uptime alerts, staging parity, DR drills, blue-green deploys, or failover work just because a doc or script exists. Unless actually verified against live config/restore proof, mark **`UNVERIFIED`**.
- **Evidence Gate (5 statuses):**
  - `PASS` requires exact `file:line`, config, or test/command output.
  - `MISSING` = confirmed gap in code, tests, migrations, or error handling.
  - `UNVERIFIED` = cannot verify from code alone (live cloud backups, PITR retention, alert delivery, real restore drills, staging runtime).
  - `N/A` / `DEFER` = genuinely not applicable or later stage.

## Standalone Workflow (Audit First, Fix Only After Approval)
1. **Audit (Read-Only):** Work thoroughly in batches through the selected stage (default: Stage 1–2; Stage 3 if requested). Auto-continue through all batches without waiting for the user to say "next".
2. **Report Practical Findings:** Include `PASS` (with proof), `MISSING`, `UNVERIFIED` (with reason), `N/A`/`DEFER`, and a **Top 5 Practical Reliability Improvements** list (exact file/flow + failure scenario + concrete fix).
3. **Wait for Approval:** Do **not** edit code, install packages, run migrations, or touch infra until the user approves.
4. **Fix & Verify:** Implement approved fixes cleanly, run relevant tests, and mark manual infra items as `UNVERIFIED (manual infra step)`.
