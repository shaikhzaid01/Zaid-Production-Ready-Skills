# Zaid Production-Ready Skills (v3.1.0)

A modular **186-item production readiness skill suite** (Parts 1–8) for AI coding agents (**Antigravity**, **Gemini CLI**, **Claude Code**, and any agent that supports `SKILL.md` skills).

### What's New in v3.1.0 (Part 8 Added — 186 Items Total)
- **Added Part 8 (10 New Items):**
  - **Security (+2):** Step-up login before sensitive changes (email/password/2FA/payouts), and login redirect allowlist (open redirect protection).
  - **Reliability (+2):** Post-deploy smoke tests on every update, and startup env/API key validation (fail fast on missing keys).
  - **Performance (+2):** GPU-only `transform` + `opacity` animations, and `IndexedDB` for large browser datasets (only when storing heavy client data).
  - **UI/UX (+2):** Plain-language summaries on every chart, and proper `autocomplete` autofill attributes on forms.
  - **Scalability (+2):** Database `UNIQUE` constraints (checking & cleaning existing duplicates first), and load shedding under real traffic spikes (Stage 3).

### Previous Highlights in v3.0.0 (Deep Audit Overhaul)
- **No More Rushed / Shallow Audits:** Master router now audits **one category at a time** (`1/5 Security` → `2/5 Reliability` → `3/5 Performance` → `4/5 UI/UX` → `5/5 Scalability`), in small batches (5–8 items), **automatically continuing** to the next category without waiting for you to type "next".
- **Mandatory Evidence Gate (5 Statuses — Zero Fake `PASS`):** Added **`UNVERIFIED`**. A `PASS` is banned without concrete proof (`file:line`, command output, query/header check, or live browser screenshot).
- **Category-Specific Deep Verification Rules:**
  - **UI / UX:** Live browser/screenshot checks across `375px`, `768px`, `1280px`, and `400%` zoom (images, overflow, alignment, button consistency, colors/contrast, dropdown/modal open position, focus restore). No live UI = mandatory `UNVERIFIED`.
  - **Security:** Route-by-route auth/RBAC/IDOR/field-allowlist checks + targeted pattern scans (secrets, raw SQL, CORS, cookies, unredacted logs, zip-bomb, SSRF).
  - **Performance:** Real query loops (N+1), indexes, image sizes/formats, `fetchpriority="high"`, search debounce/abort/min-length, bundle size, headers.
  - **Reliability:** Real timeouts, swallowed errors, `SIGTERM` shutdown, migrations, retries/DLQ, honest `UNVERIFIED` for live cloud backups/PITR/alerts.
  - **Scalability:** In-memory state checks, idempotency, `version` column, slow tasks inside requests, honest `DEFER` for heavy Stage 3 patterns.
- **Top 5 Practical Improvements:** Every audit now ends with the 5 highest-impact real-world before/after fixes (not just checkboxes).
- **`/boost` Tip:** Added guidance to pair full audits with `/boost` in Antigravity for maximum multi-pass depth *(AI cannot auto-invoke `/boost` — user types it)*.
- **Includes all 176 items (Parts 1–7)** including enhanced search debounce (300ms + min 2 chars + `AbortController` + cache + server rate-limit note).

---

## How It Works (Deep Autonomous Flow)

```mermaid
flowchart LR
    A["Call full suite or 1 skill"] --> B["Audit 1 category at a time\n(small batches + proof)"]
    B --> C["Auto-continue through\nall selected categories"]
    C --> D["Report: PASS / MISSING /\nUNVERIFIED / N/A / DEFER +\nTop 5 Improvements"]
    D --> E["You approve fixes"]
    E --> F["Fix & verify"]
```

- **Audit first (Read-Only):** Never edits code on its own.
- **No fake `PASS`:** Every `PASS` needs proof; anything untested live is marked **`UNVERIFIED`**.
- **Fix only after approval:** Waits for your `yes`, then applies approved fixes cleanly and re-verifies them.

---

## All 6 Skills (186 Total Items)

```text
skills/
├── production-readiness/                # Master router (runs all 5 categories)
├── production-readiness-security/       # 46 SECURE items (standalone)
├── production-readiness-reliability/    # 41 RELIABLE items (standalone)
├── production-readiness-performance/    # 27 FAST items (standalone)
├── production-readiness-ui-ux/          # 43 LOOKS GOOD + PREMIUM UI items (standalone)
└── production-readiness-scalability/    # 29 SCALABLE items (standalone)
```

| Skill | Items | What It Covers | Best Time to Use |
|---|---:|---|---|
| **`production-readiness`** *(Master)* | All 186 | Routes full Stage 1 / 2 / 3 audits across all 5 sibling skills (or just 1 category if you specify it) | Full project audit or before launch |
| **`production-readiness-security`** | **46** | **S1:** Argon2id, server-side API keys, RBAC, SQLi, rate limiting, secure cookies, server validation, HTTPS/HSTS, upload checks, CORS allowlist, hide passwords in logs, field-level permissions (mass assignment), own login links (open redirect)<br>**S2:** 2FA, RLS, webhook signatures, dependency updates, CSRF, CSP headers, refresh token rotation, single-use reset links, SSRF blocking, signed URLs, generic login errors, logged-in devices, secret scanning, least privilege, SAST in CI/CD, webhook time & event ID, PKCE login, zip-bomb unzip limits, step-up login<br>**S3:** WAF, DDoS, field encryption, mTLS, admin access gateway, egress control, tamper-proof audit log, passkeys, malware scan, image signing, key rotation, bot detection, DAST on staging, SBOM & package scan | Every new app, auth/API work, pre-launch |
| **`production-readiness-reliability`** | **41** | **S1:** Automated backups, API timeouts, startup key validation<br>**S2:** Structured logging, integration tests, automated rollbacks, error tracking, feature flags, health checks, staging site, graceful shutdown, React error boundaries, DLQ, uptime alerts, versioned migrations, API contract tests, graceful degradation, expand-contract migrations, queue age & lag, point-in-time recovery (PITR), request deadlines, post-deploy smoke tests<br>**S3:** OpenTelemetry tracing, p95 latency, load testing, multi-region, per-customer quotas, cache stampedes, priority queues, event streaming, auto-archival, service discovery, dedicated pools, materialized views, SLO/error budget, chaos tests, blue-green deploys, RTO/RPO, synthetic monitoring, DR drills, nightly data reconciliation | Backups & timeouts Day 1; full check pre-launch |
| **`production-readiness-performance`** | **27** | **S1:** Search debounce, lazy-load images, WebP, pagination, N+1 fixes, DB indexes, `fetchpriority="high"` main image<br>**S2:** Redis caching, Brotli, CDN, code splitting, connection pooling, browser caching, parallel API calls, virtual scrolling, duplicate request prevention, Core Web Vitals budgets, unused JS/CSS removal, `content-visibility: auto`, idle-time tasks, `transform`/`opacity`-only animations<br>**S3:** ETags (`304`), cancel stale requests, batch DB writes, `EXPLAIN ANALYZE`, HTTP/3, IndexedDB for big client data | Slow pages, list/search views, pre-launch |
| **`production-readiness-ui-ux`** | **43** | **S1:** Skeleton loaders, CLS prevention, responsive layouts, empty states, clear form errors, button click feedback<br>**S2:** Optimistic UI, transitions, dark mode, toasts, undo, error states with retry, design tokens, contrast, keyboard nav, reduced motion, scroll restore, deep links, unsaved changes warning, disabled reason, breadcrumbs, dialog focus restore, container queries, 400% zoom reflow, form autofill (`autocomplete`)<br>**S3:** `Ctrl+K` palette, onboarding tour, progressive disclosure, autosave drafts, multi-step forms, search filters, tooltips, bulk actions, locale dates/money, offline mode, version history, notification inbox, custom dashboard, saved table views, multi-language (i18n/RTL), notification preferences, live editing presence, chart summaries | Building/polishing UI & accessibility |
| **`production-readiness-scalability`** | **29** | **S2:** Job queues, idempotency keys, retry with exponential backoff, object storage, API versioning, version column (optimistic locking), DB `UNIQUE` rules<br>**S3:** Stateless servers, horizontal scaling, load balancing, circuit breakers, autoscaling, read replicas, table partitioning, backpressure, concurrency caps, API gateway, WebSocket pub/sub, distributed locks, CQRS, DB sharding, transactional outbox, saga pattern, request coalescing, CDC, BFF for web & mobile, worker autoscaling on queue growth, read-your-writes, load shedding | **Only when real traffic needs it** |

---

## Bonus Standalone Skill (Anti-AI-Slop Craft)

| Skill | Items | What It Covers | Best Time to Use |
|---|---:|---|---|
| **`liquid-glass-ui`** | **10** | iPhone-grade Liquid Glass & physics micro-interactions (separate from production-readiness): liquid glass tab pill, progressive header blur (`0–20px`), morphing search bar, momentum projection, rubber-banding overscroll, tilt specular tracking, origin-aware menu, toggle squash-and-stretch, hold-to-confirm (`1s`), and island morph | Upgrading UI polish so apps don't look like generic AI slop |

---

## Which Stage Should You Use?

| Stage | When to Use | Rule of Thumb |
|---|---|---|
| **Stage 1 — MVP / Day 1** | Building a new app or prototype | Core security, backups, timeouts, basic speed & UI states |
| **Stage 2 — Pre-Launch** *(default)* | Before deploying to real users | All Stage 1 + Stage 2 items; defer Stage 3 |
| **Stage 3 — Scale / Enterprise** | High traffic, strict SLAs, compliance | Add heavy scalability, DevSecOps & enterprise controls |

> **Golden Rule:** Never add **CQRS, sharding, distributed locks, multi-region, service discovery, saga pattern, transactional outbox, CDC, or BFF** to a small app.

---

## How to Install

### Option A — Install All 6 Skills (Recommended)
```bash
git clone https://github.com/shaikhzaid01/Zaid-Production-Ready-Skills.git
```

- **Antigravity (Windows PowerShell):**
  ```powershell
  Copy-Item -Recurse -Force ".\Zaid-Production-Ready-Skills\skills\*" "$HOME\.gemini\config\skills\"
  ```
- **Antigravity (macOS / Linux):**
  ```bash
  cp -r ./Zaid-Production-Ready-Skills/skills/* ~/.gemini/config/skills/
  ```
- **Claude Code:**
  ```bash
  cp -r ./Zaid-Production-Ready-Skills/skills/* ~/.claude/skills/
  ```

### Option B — Install Only 1 Specific Skill (Example: Security Only)
- **Antigravity (Windows PowerShell):**
  ```powershell
  Copy-Item -Recurse -Force ".\Zaid-Production-Ready-Skills\skills\production-readiness-security" "$HOME\.gemini\config\skills\"
  ```
- **Antigravity (macOS / Linux):**
  ```bash
  cp -r ./Zaid-Production-Ready-Skills/skills/production-readiness-security ~/.gemini/config/skills/
  ```

Open a **new chat** after copying so your agent discovers the skills.

---

## Copy-Paste Prompts

### Full Suite (Calls All 5 Categories)
- **Default (Stage 2 Pre-Launch):**
  > Use `production-readiness` to audit this project. Report first and wait for my approval before fixing anything.
- **Stage 1 (New App / MVP):**
  > Use `production-readiness` in **Stage 1 (MVP)** mode to audit this project.
- **Stage 3 (High Traffic / Scale):**
  > Use `production-readiness` in **Stage 3 (Scale)** mode. Separate what I truly need now from over-engineering.

### Specific Skill Only
- `Use production-readiness-security to audit this project.`
- `Use production-readiness-reliability to audit this project.`
- `Use production-readiness-performance to audit this project.`
- `Use production-readiness-ui-ux to audit this project.`
- `Use production-readiness-scalability to audit this project.`

---

## What the Audit Output Looks Like

> **Production Readiness Audit — Stage 2 (Pre-Launch)**
> - **Stack detected:** Laravel + MySQL + Vite
> - **Summary:** `12 PASS` · `9 MISSING` · `5 UNVERIFIED` · `3 N/A` · `18 DEFER`
>
> **Missing & Critical Findings (Prioritized)**
>
> | # | Item | Category | Stage | Evidence / Red Flag | Proposed Fix |
> |---:|---|---|---:|---|---|
> | 1 | Rate limiting | Security | 1 | `routes/api.php:18` — no `throttle` middleware on `/login` | Add `throttle:5,1` on auth routes |
>
> **Top 5 Practical Improvements**
> 1. **`routes/api.php:18` (`/login`)** — Unlimited login attempts → Add `throttle:5,1` rate limiter.
>
> *Ready to fix the MISSING items above? Tell me which numbers to apply (or "all Stage 1").*

---

## Updating or Removing

- **Update:** Run `git pull` and copy the updated skill folder(s) into your skills directory.
- **Remove:** Delete any `production-readiness*` folder from your skills directory (nothing else is affected).

---

## License

Licensed under the **Apache License 2.0** (see [LICENSE](./LICENSE)). Free to use, copy, modify, and distribute with attribution. Provided "as is" without warranty.
