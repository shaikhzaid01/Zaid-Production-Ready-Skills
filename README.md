# Zaid Production-Ready Skills

A complete, modular **136-item production readiness skill** for AI coding agents (**Antigravity**, **Gemini CLI**, **Claude Code**, and any agent that supports `SKILL.md` skills).

Instead of pasting a giant checklist into every prompt (and over-engineering small apps), this skill organizes all 136 checks into **5 focused reference files** and **3 clear stages**.

---

## How It Works (2-Step Flow)

```mermaid
flowchart LR
    A["You ask for an audit"] --> B["Agent reads only the matching stage & files"]
    B --> C["Step 1: Audit Report\n(PASS / MISSING / N/A / DEFER)"]
    C --> D["You approve which MISSING items to fix"]
    D --> E["Step 2: Agent fixes & verifies approved items"]
```

- **Step 1 — Audit (Read-Only):** The agent inspects your project and reports what passes, what is missing, what does not apply, and what should wait until later.
- **Step 2 — Fix After Approval:** The agent **waits for your permission** before editing code, installing packages, changing infrastructure, or running migrations. Every fix is verified (or marked `UNVERIFIED` if it requires manual infra access).

---

## What's Inside Each File (136 Total Items)

```text
skills/
└── production-readiness/
    ├── SKILL.md                    # Main router: stage picker, Audit -> Fix rules, report format
    └── references/
        ├── security.md             # 35 items — Auth, secrets, API & enterprise security
        ├── reliability.md          # 31 items — Backups, monitoring, testing & recovery
        ├── performance.md          # 19 items — Speed, caching, queries & assets
        ├── ui-ux.md                # 33 items — UX polish, accessibility & power-user UI
        └── scalability.md          # 18 items — Queues, scaling & high-traffic architecture
```

| File | Items | What It Covers | Best Time to Use |
|---|---:|---|---|
| **`SKILL.md`** | Router | Chooses the right stage (1 / 2 / 3), tells the agent **not** to load unnecessary files, enforces the Audit → Approval → Fix workflow, and defines the report format | Auto-loaded whenever you trigger the skill |
| **`references/security.md`** | **35** | **Stage 1:** Argon2id password hashing, server-side API keys, RBAC, SQLi prevention, rate limiting, secure cookies, server validation, HTTPS/HSTS, upload checks<br>**Stage 2:** 2FA, row-level security (RLS), webhook signatures, dependency updates, CSRF, CSP headers, refresh token rotation, single-use reset links, SSRF blocking, expiring signed URLs, generic login errors, active devices list, secret scanning, least privilege<br>**Stage 3:** WAF, DDoS protection, field-level encryption, mTLS, admin access gateway, egress control, tamper-proof audit logs, passkeys, malware scanning, container signing, key rotation, bot detection | Every new app, auth/API work, and before every launch |
| **`references/reliability.md`** | **31** | **Stage 1:** Automated backups, API timeouts<br>**Stage 2:** Structured logging, integration tests, automated rollbacks, error tracking, feature flags, health checks (`/healthz`, `/readyz`), staging site, graceful shutdown, React error boundaries, dead-letter queue (DLQ), uptime alerts, versioned migrations, API contract tests<br>**Stage 3:** OpenTelemetry tracing, p95 latency monitoring, load testing, multi-region deployment, per-customer quotas, cache stampede protection, priority job queues, event streaming, auto-archival, service discovery, dedicated worker pools, materialized views, SLO/error budget, chaos tests, blue-green deploys, RTO/RPO | Backups & timeouts on Day 1; full file before launch; Stage 3 when uptime SLAs require it |
| **`references/performance.md`** | **19** | **Stage 1:** Search debounce, lazy-load images, WebP conversion, API pagination, N+1 query fixes, database indexes<br>**Stage 2:** Redis caching, Brotli compression, CDN, page-level code splitting, connection pooling, browser caching, parallel API calls, virtual scrolling, duplicate request prevention<br>**Stage 3:** ETags (`304`), cancel outdated requests (`AbortController`), batched DB writes, `EXPLAIN ANALYZE` | When building list/search pages, before launch, or when pages feel slow |
| **`references/ui-ux.md`** | **33** | **Stage 1:** Skeleton loaders, prevent layout shift (CLS), responsive layouts, empty states, clear form errors, button click feedback<br>**Stage 2:** Optimistic UI, smooth transitions, dark mode, toasts, undo button, error states with retry, shared design tokens, colour contrast, keyboard navigation, reduced motion, scroll position memory, deep links, unsaved changes warning, explain disabled buttons<br>**Stage 3 (Premium UI):** `Ctrl+K` command palette, onboarding tour, progressive disclosure, autosave drafts, multi-step forms, search filters, tooltips, bulk actions, locale-aware dates/money, offline mode, version history, notification inbox, customizable dashboard | While building UI, polishing UX, or auditing accessibility |
| **`references/scalability.md`** | **18** | **Stage 2 (Early Growth):** Job queues for heavy work, idempotency keys, retry with exponential backoff, object storage (S3/R2/GCS)<br>**Stage 3 (High Traffic):** Stateless servers, horizontal scaling, load balancing, circuit breakers, autoscaling, DB read replicas, table partitioning, backpressure, job concurrency limits, API gateway, WebSocket pub/sub broadcast, distributed locks, CQRS, database sharding | **Only when real traffic or heavy background jobs need it** (never on Day 1 of a small app) |

---

## Which Stage Should You Use?

| Stage | When to Use It | What Gets Checked | What Stays Deferred |
|---|---|---|---|
| **Stage 1 — MVP / Day 1** | Building a new project, side project, or prototype | Core security, automated backups, API timeouts, basic speed & usable UI states | Enterprise security, multi-region, CQRS, sharding, chaos tests |
| **Stage 2 — Pre-Launch** | Ready to deploy to real users | All Stage 1 + Stage 2 items across Security, Reliability, Performance, UI/UX, and light Scalability (queues, idempotency, retries, object storage) | Heavy Stage 3 architecture & enterprise infra |
| **Stage 3 — Scale / Enterprise** | Growing user base, high traffic, strict uptime SLAs, or compliance needs | Full audit including `scalability.md` and all Stage 3 items | Anything that clearly does not fit your app (`N/A`) |

> **Golden Rule:** Never add **CQRS, database sharding, distributed locks, multi-region, or service discovery** to a small app just to tick a box.

---

## How to Install

### 1. Clone the repository
```bash
git clone https://github.com/shaikhzaid01/Zaid-Production-Ready-Skills.git
```

### 2. Copy `skills/production-readiness` into your agent's skills folder

- **Antigravity (Windows PowerShell):**
  ```powershell
  Copy-Item -Recurse ".\Zaid-Production-Ready-Skills\skills\production-readiness" "$HOME\.gemini\config\skills\production-readiness"
  ```
- **Antigravity (macOS / Linux):**
  ```bash
  cp -r ./Zaid-Production-Ready-Skills/skills/production-readiness ~/.gemini/config/skills/production-readiness
  ```
- **Claude Code:**
  ```bash
  cp -r ./Zaid-Production-Ready-Skills/skills/production-readiness ~/.claude/skills/production-readiness
  ```
- **Single Project Only (Team / Repo-local):**
  - Antigravity: copy into `.agents/skills/production-readiness` inside your project root.
  - Claude Code: copy into `.claude/skills/production-readiness` inside your project root.

### 3. Start a new chat
Most agents discover newly installed skills when you open a **new conversation/session**.

---

## Copy-Paste Prompts (How to Trigger Each Mode)

### Full Stage Audits
- **Stage 1 — New App / MVP:**
  > Use `production-readiness` in **Stage 1 (MVP)** mode to audit this project. Give me the report first and wait for my approval before fixing anything.
- **Stage 2 — Before Launch:**
  > Use `production-readiness` in **Stage 2 (Pre-Launch)** mode. Check what is PASS, MISSING, N/A, or DEFER. Do not edit code until I approve which items to fix.
- **Stage 3 — High Traffic / Scale:**
  > Run a **Stage 3 (Scale / Enterprise)** audit using `production-readiness`. Clearly separate what I truly need now from what would be over-engineering.

### Focused Single-Category Audits
- **Security only:**
  > Run only the **security** checklist (`references/security.md`) from `production-readiness` on this project.
- **Reliability / Backups / Monitoring only:**
  > Run only the **reliability** checklist (`references/reliability.md`) from `production-readiness`.
- **Performance / Speed only:**
  > Run only the **performance** checklist (`references/performance.md`) from `production-readiness`.
- **UI / UX / Accessibility only:**
  > Run only the **ui-ux** checklist (`references/ui-ux.md`) from `production-readiness`.
- **Scalability only:**
  > Run only the **scalability** checklist (`references/scalability.md`) from `production-readiness` and tell me if my app actually needs any of these yet.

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

- **Update:** Pull the latest changes (`git pull`) and copy `skills/production-readiness` over your installed folder.
- **Remove:** Delete the `production-readiness` folder from your agent's skills directory (nothing else is modified).

---

## License

Licensed under the **Apache License 2.0** (see [LICENSE](./LICENSE)). You are free to use, copy, modify, and distribute this skill with attribution. Provided "as is" without warranty.
