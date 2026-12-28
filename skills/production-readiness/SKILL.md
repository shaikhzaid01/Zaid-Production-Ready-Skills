---
name: production-readiness
description: >-
  Audit and harden any app for production using a 136-item staged checklist
  (Security, Reliability, Performance, UI/UX, Scalability). Use when planning a
  new app, reviewing before launch/deploy, asking "is this production ready?", or
  explicitly hardening security, speed, UX, reliability, or scale. Always audits
  first and asks permission before applying fixes.
---

# Production Readiness Skill (136 Items, 3 Stages)

## Core Rule: Audit First, Fix Only After Approval
Never dump all 136 items into a project on Day 1. Work in two steps:

1. **Step 1 — Audit (Read-Only):** Inspect the project and produce a concise table with one status per checked item:
   - `PASS` — Properly implemented and verified.
   - `MISSING` — Needed for the selected stage, not present or weak.
   - `N/A` — Does not apply to this app's stack or features.
   - `DEFER` — Good practice, but belongs to a later stage (avoid over-engineering).
2. **Step 2 — Ask, Then Fix:** Present the prioritized `MISSING` items (Security & Backups first, then Reliability, Performance, UI/UX, Scalability). **Ask the user for permission** before editing code, installing packages, changing infrastructure, or running migrations. Implement approved fixes cleanly, one logical group at a time, and verify each change.

---

## Stage Selection & Progressive Loading (Do NOT Read Every File)

Pick the stage that matches the user's project, then read **only** the matching reference files:

| Stage | When to Use | Reference Files to Read |
|---|---|---|
| **Stage 1 — MVP / Day 1** | New app, prototype, early build | `references/security.md` (Stage 1 items) + `references/reliability.md` (Backups & Timeouts) + basic `references/performance.md` & `references/ui-ux.md` (Stage 1) |
| **Stage 2 — Pre-Launch** | Before shipping to real users | All Stage 1 + Stage 2 items in `security.md`, `reliability.md`, `performance.md`, `ui-ux.md` (skip Stage 3 items) |
| **Stage 3 — Scale / Enterprise** | High traffic, strict SLAs, multi-team apps | Add `references/scalability.md` + Stage 3 items from the other 4 files |
| **Focused Audit** | User asks about one area (e.g., "only security") | Read only that single reference file |

### Priority Order
1. **Security & Backups** (always first).
2. **Reliability & Error Tracking** (know immediately when things break).
3. **Performance & UI/UX** (fast, clear, accessible user experience).
4. **Scalability & Enterprise Architecture** (only when real traffic or business needs justify the complexity — never add CQRS, sharding, distributed locks, multi-region, or service discovery to a small app).

---

## Reference Index

| Category | File | Items | Focus |
|---|---|---|---|
| **Security** | [security.md](./references/security.md) | 35 | Auth, secrets, injection, CSRF/CSP/SSRF, uploads, WAF, mTLS, audit logs, passkeys |
| **Reliability** | [reliability.md](./references/reliability.md) | 31 | Backups, logging, tracing, error tracking, health checks, staging, DLQ, SLO, chaos, blue-green |
| **Performance** | [performance.md](./references/performance.md) | 19 | Caching, debounce, WebP, pagination, N+1, Brotli, CDN, indexes, code splitting, ETags, `EXPLAIN ANALYZE` |
| **UI / UX** | [ui-ux.md](./references/ui-ux.md) | 33 | Skeletons, empty/error states, responsive, dark mode, toasts, undo, a11y, `Ctrl+K`, drafts, offline mode |
| **Scalability** | [scalability.md](./references/scalability.md) | 18 | Queues, stateless servers, load balancing, circuit breakers, idempotency, autoscaling, CQRS, sharding |

---

## Audit Report Format

Keep the report short, grouped by priority:

```markdown
## Production Readiness Audit — [Stage 1 / 2 / 3]
- **Stack detected:** [framework, DB, hosting]
- **Summary:** X PASS · Y MISSING · Z N/A · W DEFER

### Missing (Prioritized)
| # | Item | Category | Stage | Why It Matters | Proposed Fix |
|---|---|---|---|---|---|

### Passed / N/A / Deferred (Short Summary)
- **PASS:** ...
- **N/A:** ...
- **DEFER:** ... (add later when traffic grows)

Ready to fix the MISSING items above? Tell me which numbers to apply (or "all Stage 1").
```

---

## Fixing Rules
- Reuse the project's existing libraries, auth system, ORM, and design system before adding new packages.
- Never silently install packages, rotate secrets, run destructive DB migrations, or deploy live infrastructure.
- After each approved fix, run the relevant test/build check and mark any unverified infra item (like WAF, DDoS, CDN, backups, multi-region) as **UNVERIFIED (manual infra step)** instead of claiming it is done.
