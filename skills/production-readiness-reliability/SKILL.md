---
name: production-readiness-reliability
version: 2.0.0
description: >-
  Standalone 31-item production reliability checklist (Stages 1-3): backups, timeouts, structured logging, tracing, error tracking, health checks, staging, feature flags, graceful shutdown, DLQ, alerts, migrations, contract/load/chaos tests, SLO, blue-green, RTO/RPO. Audits read-only first and asks permission before fixing.
---

# Reliability Checklist (31 Items)

Add **backups and timeouts** on Day 1. Add observability, health checks, and staging before launch. Add multi-region, event streaming, and chaos testing only when uptime SLAs justify them.

---

## Stage 1 â€” MVP / Day 1 (Survival Basics)

1. **Add automated backups** *(Part 1 #26)* â€” Protect against accidental deletes, bad migrations, or outages. Untested backups do not count.
   - *Check / Fix:* Schedule daily automated DB/storage backups off-site, set retention, and test restoring to a separate test DB.
2. **Set API timeouts** *(Part 1 #29)* â€” Never let outgoing HTTP or DB calls hang forever and freeze your app.
   - *Check / Fix:* Configure explicit connect + read timeouts on every HTTP client, webhook sender, and external SDK call.

---

## Stage 2 â€” Pre-Launch (Know When Things Break)

3. **Implement structured logging** *(Part 1 #27)* â€” Write JSON logs with consistent fields (timestamp, level, request ID, route, error code) so searching bugs is fast.
   - *Check / Fix:* Replace bare `console.log`/`print` with a structured logger and redact tokens, passwords, and PII.
4. **Add integration tests** *(Part 1 #30)* â€” Verify real user flows (auth, DB writes, API validation, errors) work together, not just isolated functions.
   - *Check / Fix:* Add focused integration tests for critical flows and run them in CI before deploy.
5. **Implement automated rollbacks** *(Part 1 #31)* â€” If a new release breaks production, revert quickly instead of scrambling manually.
   - *Check / Fix:* Configure deploy pipeline health checks and one-click/auto rollback to the previous working artifact (note: DB down migrations are not always lossless).
6. **Add error tracking** *(Part 2 #13)* â€” Catch production crashes with full stack traces and release versions before users complain.
   - *Check / Fix:* Integrate Sentry/Bugsnag/equivalent with source maps, environment tags, and sensitive-field scrubbing.
7. **Add feature flags** *(Part 2 #14)* â€” Turn risky features on/off instantly without redeploying the entire app.
   - *Check / Fix:* Gate major new features behind server-backed or env-configured flags with safe defaults.
8. **Add health checks** *(Part 2 #15)* â€” Give load balancers and monitors a quick endpoint to verify the app (and critical DB/cache) is alive.
   - *Check / Fix:* Expose `/healthz` (liveness) and `/readyz` (readiness checking DB/cache connectivity) without leaking internal secrets.
9. **Set up a staging site** *(Part 2 #16)* â€” Test releases and migrations in a production-like environment before touching real users.
   - *Check / Fix:* Create a separate staging environment with isolated DB, test keys, and anonymized/fake data (never real prod dumps).
10. **Add graceful shutdown** *(Part 3 #25)* â€” On deploy or restart, finish in-flight requests and close DB connections cleanly instead of dropping users.
    - *Check / Fix:* Handle `SIGTERM`/`SIGINT` to stop accepting new traffic, drain active requests with a deadline, then close pools.
11. **Add React error boundaries** *(Part 3 #26)* â€” Prevent one broken UI widget from crashing the entire frontend into a blank screen.
    - *Check / Fix:* Wrap app routes/sections in Error Boundary components showing a friendly fallback + retry button and logging the error.
12. **Add a dead-letter queue (DLQ)** *(Part 3 #27)* â€” Save permanently failed background jobs for inspection and replay instead of silently losing them.
    - *Check / Fix:* Configure max retry attempts, route exhausted jobs to a DLQ, and alert when DLQ count grows.
13. **Add uptime alerts** *(Part 3 #28)* â€” Get notified immediately when the site goes down or error rates spike.
    - *Check / Fix:* Set external uptime monitors hitting `/healthz` with alert notifications (email/Slack/SMS).
14. **Version database migrations** *(Part 3 #29)* â€” Track every schema change in Git so staging and production stay in sync and reproducible.
    - *Check / Fix:* Use numbered migration files through the framework's migration tool; never edit old applied migrations manually.
15. **Add API contract tests** *(Part 5 #16)* â€” Ensure backend response changes do not silently break frontend, mobile apps, or external partners.
    - *Check / Fix:* Validate API responses against OpenAPI/JSON Schema/consumer contract tests in CI.

---

## Stage 3 â€” Scale / Enterprise Reliability

16. **Add OpenTelemetry tracing** *(Part 1 #28)* â€” Trace a single request across API, queue, DB, and microservices to pinpoint slow or failing steps.
    - *Check / Fix:* Instrument app with OpenTelemetry SDK exporting traces to your observability backend.
17. **Monitor p95 API latency** *(Part 1 #32)* â€” Averages hide slow experiences; p95 shows what the slowest 5% of real requests feel like.
    - *Check / Fix:* Track p50/p95/p99 latency per route and alert on sustained regressions.
18. **Load test my app** *(Part 3 #30)* â€” Discover breaking points, memory leaks, and DB bottlenecks before a traffic spike does.
    - *Check / Fix:* Run scripted load tests (e.g., k6/Artillery) against staging using realistic traffic patterns.
19. **Run my app in many regions** *(Part 4 #12)* â€” Keep serving users from a healthy region if an entire cloud region goes down.
    - *Check / Fix:* Deploy active-passive or active-active regions with DNS failover and replicated data (beware latency/consistency tradeoffs).
20. **Set a limit for each customer** *(Part 4 #13)* â€” Stop one noisy tenant from starving resources for all other customers.
    - *Check / Fix:* Apply per-tenant quotas for API calls, storage, and background jobs.
21. **Prevent cache stampedes** *(Part 4 #14)* â€” When a hot cache key expires, avoid hundreds of requests hitting the DB at the exact same moment.
    - *Check / Fix:* Use singleflight/request coalescing, short random TTL jitter, or stale-while-revalidate.
22. **Give background jobs a priority** *(Part 4 #15)* â€” Urgent tasks (OTP emails, payment confirmations) must not wait behind slow bulk exports.
    - *Check / Fix:* Separate queues by priority (`high`, `default`, `low`) with dedicated worker allocations.
23. **Add event streaming** *(Part 4 #16)* â€” Decouple high-volume services using durable event streams (e.g., Kafka/Redpanda/NATS).
    - *Check / Fix:* Publish immutable domain events with schema versioning and idempotent consumers.
24. **Archive old data automatically** *(Part 4 #17)* â€” Keep main tables fast and backup sizes manageable by moving cold historical rows to archive storage.
    - *Check / Fix:* Schedule batched archival jobs (with retention/compliance checks) moving old rows to cold tables or object storage.
25. **Add service discovery** *(Part 4 #18)* â€” Let dynamic microservices locate each other without hardcoded IPs.
    - *Check / Fix:* Use platform DNS/Kubernetes Services or a service registry with active health checks.
26. **Give each job its own pool** *(Part 4 #19)* â€” Isolate heavy jobs so one stuck report job does not block critical workers.
    - *Check / Fix:* Configure separate worker pools/concurrency limits per job class (bulkhead pattern).
27. **Use materialized views** *(Part 4 #20)* â€” Pre-compute expensive dashboard/analytics queries instead of recalculating them on every page load.
    - *Check / Fix:* Create DB materialized views with scheduled/incremental refresh and indexes.
28. **Set an SLO and an error budget** *(Part 5 #14)* â€” Define measurable uptime/latency targets (e.g., 99.9%) and pause risky launches when the error budget runs out.
    - *Check / Fix:* Document SLIs/SLOs and add dashboards tracking burn rate.
29. **Run chaos tests** *(Part 5 #15)* â€” Intentionally simulate crashes, slow dependencies, or packet drops to prove recovery works.
    - *Check / Fix:* Run controlled failure experiments in staging (later carefully in prod) and verify alerts/fallbacks fire.
30. **Use blue-green deployment** *(Part 5 #17)* â€” Ship the new version alongside the old one, verify it, then switch traffic instantly for zero-downtime releases and fast rollback.
    - *Check / Fix:* Provision parallel environments behind your load balancer/router with automated smoke checks before cutover.
31. **Set my RTO and RPO** *(Part 5 #18)* â€” Define maximum acceptable downtime (**RTO**) and maximum acceptable data loss (**RPO**) so backup/recovery design matches business needs.
    - *Check / Fix:* Document RTO/RPO targets and verify restore drills actually hit both numbers.

---

## Standalone Workflow (Audit First, Fix Only After Approval)
1. **Audit (Read-Only):** Check every item for the chosen stage (default: Stage 1–2 for normal apps; Stage 3 only if requested or traffic justifies it). Report `PASS`, `MISSING`, `N/A`, or `DEFER`.
2. **Wait for Approval:** List prioritized `MISSING` items with why they matter and the proposed fix. Do **not** edit code, install packages, run migrations, or touch infra until the user approves.
3. **Fix & Verify:** Implement approved items cleanly using existing repo tools, run relevant checks/tests, and mark manual infra items as `UNVERIFIED (manual infra step)`.