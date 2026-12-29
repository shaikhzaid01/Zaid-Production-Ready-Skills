# Zaid Production-Ready Skills (v2.1.0)

A modular **164-item production readiness skill suite** (Parts 1–6) for AI coding agents (**Antigravity**, **Gemini CLI**, **Claude Code**, and any agent that supports `SKILL.md` skills).

### What's New in v2.1.0
- **Added Part 6 (+28 items → 164 total):**
  - **Security (+6):** CORS allowlist (with API auth reminder), log password redaction, SAST in CI/CD, webhook timestamp & event ID replay check, DAST on staging, SBOM & package scanning.
  - **Scalability (+6):** API versioning, transactional outbox, saga pattern, request coalescing, CDC, BFF for web & mobile.
  - **Reliability (+6):** Graceful degradation, expand-contract migrations, queue age & lag monitoring, synthetic monitoring, DR drills, nightly data reconciliation.
  - **Performance (+4):** `fetchpriority="high"` on main/LCP image, Core Web Vitals budgets, unused JS/CSS removal, HTTP/3.
  - **UI / UX (+6):** Breadcrumbs, restore focus after dialog, saved table views, multi-language (i18n/RTL), notification preferences, live editing presence.
- **v2.0.0 Architecture:** 6 standalone skills (**zero duplicate text**) — call `production-readiness` for all 5 categories, or just 1 specific skill (e.g., `production-readiness-security`).
- Fixed UTF-8 dash encoding across all 5 standalone skill files.

---

## How It Works (2-Step Flow)

```mermaid
flowchart LR
    A["Call full suite or 1 specific skill"] --> B["Step 1: Read-Only Audit\n(PASS / MISSING / N/A / DEFER)"]
    B --> C["You approve which MISSING items to fix"]
    C --> D["Step 2: Agent fixes & verifies approved items"]
```

- **Audit first (Read-Only):** Never edits code on its own.
- **Fix only after approval:** Waits for your `yes`, then applies approved fixes cleanly and verifies them (marking manual infra items as `UNVERIFIED`).

---

## All 6 Skills (164 Total Items)

```text
skills/
├── production-readiness/                # Master router (runs all 5 categories)
├── production-readiness-security/       # 41 SECURE items (standalone)
├── production-readiness-reliability/    # 37 RELIABLE items (standalone)
├── production-readiness-performance/    # 23 FAST items (standalone)
├── production-readiness-ui-ux/          # 39 LOOKS GOOD + PREMIUM UI items (standalone)
└── production-readiness-scalability/    # 24 SCALABLE items (standalone)
```

| Skill | Items | What It Covers | Best Time to Use |
|---|---:|---|---|
| **`production-readiness`** *(Master)* | All 164 | Routes full Stage 1 / 2 / 3 audits across all 5 sibling skills (or just 1 category if you specify it) | Full project audit or before launch |
| **`production-readiness-security`** | **41** | **S1:** Argon2id, server-side API keys, RBAC, SQLi, rate limiting, secure cookies, server validation, HTTPS/HSTS, upload checks, CORS allowlist, hide passwords in logs<br>**S2:** 2FA, RLS, webhook signatures, dependency updates, CSRF, CSP headers, refresh token rotation, single-use reset links, SSRF blocking, signed URLs, generic login errors, logged-in devices, secret scanning, least privilege, SAST in CI/CD, webhook time & event ID<br>**S3:** WAF, DDoS, field encryption, mTLS, admin access gateway, egress control, tamper-proof audit log, passkeys, malware scan, image signing, key rotation, bot detection, DAST on staging, SBOM & package scan | Every new app, auth/API work, pre-launch |
| **`production-readiness-reliability`** | **37** | **S1:** Automated backups, API timeouts<br>**S2:** Structured logging, integration tests, automated rollbacks, error tracking, feature flags, health checks, staging site, graceful shutdown, React error boundaries, DLQ, uptime alerts, versioned migrations, API contract tests, graceful degradation, expand-contract migrations, queue age & lag<br>**S3:** OpenTelemetry tracing, p95 latency, load testing, multi-region, per-customer quotas, cache stampedes, priority queues, event streaming, auto-archival, service discovery, dedicated pools, materialized views, SLO/error budget, chaos tests, blue-green deploys, RTO/RPO, synthetic monitoring, DR drills, nightly data reconciliation | Backups & timeouts Day 1; full check pre-launch |
| **`production-readiness-performance`** | **23** | **S1:** Search debounce, lazy-load images, WebP, pagination, N+1 fixes, DB indexes, `fetchpriority="high"` main image<br>**S2:** Redis caching, Brotli, CDN, code splitting, connection pooling, browser caching, parallel API calls, virtual scrolling, duplicate request prevention, Core Web Vitals budgets, unused JS/CSS removal<br>**S3:** ETags (`304`), cancel stale requests, batch DB writes, `EXPLAIN ANALYZE`, HTTP/3 | Slow pages, list/search views, pre-launch |
| **`production-readiness-ui-ux`** | **39** | **S1:** Skeleton loaders, CLS prevention, responsive layouts, empty states, clear form errors, button click feedback<br>**S2:** Optimistic UI, transitions, dark mode, toasts, undo, error states with retry, design tokens, contrast, keyboard nav, reduced motion, scroll restore, deep links, unsaved changes warning, disabled reason, breadcrumbs, dialog focus restore<br>**S3:** `Ctrl+K` palette, onboarding tour, progressive disclosure, autosave drafts, multi-step forms, search filters, tooltips, bulk actions, locale dates/money, offline mode, version history, notification inbox, custom dashboard, saved table views, multi-language (i18n/RTL), notification preferences, live editing presence | Building/polishing UI & accessibility |
| **`production-readiness-scalability`** | **24** | **S2:** Job queues, idempotency keys, retry with exponential backoff, object storage, API versioning<br>**S3:** Stateless servers, horizontal scaling, load balancing, circuit breakers, autoscaling, read replicas, table partitioning, backpressure, concurrency caps, API gateway, WebSocket pub/sub, distributed locks, CQRS, DB sharding, transactional outbox, saga pattern, request coalescing, CDC, BFF for web & mobile | **Only when real traffic needs it** |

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
> - **Summary:** `14 PASS` · `9 MISSING` · `3 N/A` · `18 DEFER`
>
> **Missing (Prioritized)**
>
> | # | Item | Category | Stage | Why It Matters | Proposed Fix |
> |---:|---|---|---:|---|---|
> | 1 | Rate limiting | Security | 1 | Blocks brute-force login attempts | Add `throttle` middleware on auth routes |
>
> *Ready to fix the MISSING items above? Tell me which numbers to apply (or "all Stage 1").*

---

## Updating or Removing

- **Update:** Run `git pull` and copy the updated skill folder(s) into your skills directory.
- **Remove:** Delete any `production-readiness*` folder from your skills directory (nothing else is affected).

---

## License

Licensed under the **Apache License 2.0** (see [LICENSE](./LICENSE)). Free to use, copy, modify, and distribute with attribution. Provided "as is" without warranty.
