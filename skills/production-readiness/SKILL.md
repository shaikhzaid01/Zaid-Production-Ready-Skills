---
name: production-readiness
version: 2.2.0
description: >-
  Master router for the 176-item production readiness suite (v2.2.0, Parts 1-7).
  When called directly, runs a full staged audit across all 5 sibling skills
  (security, reliability, performance, ui-ux, scalability). When the user asks
  for a specific area, loads only that standalone skill. Always audits read-only
  first and asks permission before fixing.
---

# Production Readiness Suite — Master Router (v2.2.0, 176 Items)

## Routing Rules (Full vs Specific)
- **Called directly (`production-readiness`, "is this production ready?", launch audit):** Run the **full audit across all 5 categories** for the selected stage (default: **Stage 2 — Pre-Launch** if the user does not specify a stage; keep **Stage 3** items marked `DEFER` unless requested or real traffic justifies them).
- **Specific category requested (e.g., "only security", "only performance"):** Load **only** that single sibling skill — do **not** read the other 4.

## Sibling Skills (Standalone — Zero Duplication)
Each sibling skill lives next to this folder (`../<skill-name>/SKILL.md`) and can also be installed and used completely on its own:

| Category | Skill Name | Path | Items |
|---|---|---|---:|
| **Security** | `production-readiness-security` | `../production-readiness-security/SKILL.md` | 44 |
| **Reliability** | `production-readiness-reliability` | `../production-readiness-reliability/SKILL.md` | 39 |
| **Performance** | `production-readiness-performance` | `../production-readiness-performance/SKILL.md` | 25 |
| **UI / UX** | `production-readiness-ui-ux` | `../production-readiness-ui-ux/SKILL.md` | 41 |
| **Scalability** | `production-readiness-scalability` | `../production-readiness-scalability/SKILL.md` | 27 |

*If a sibling skill file is missing because only `production-readiness` was installed, tell the user clearly which skill folder is missing instead of guessing its items.*

---

## Core Workflow: Audit First, Fix Only After Approval

1. **Step 1 — Pick Stage:**
   - **Stage 1 — MVP / Day 1:** New app / prototype (Security Stage 1, Backups & Timeouts, basic Performance & UI/UX).
   - **Stage 2 — Pre-Launch (default):** Before shipping to real users (all Stage 1 + Stage 2 items across all 5 skills; defer Stage 3).
   - **Stage 3 — Scale / Enterprise:** High traffic, strict SLAs, multi-team apps (full audit including heavy scalability, DevSecOps, distributed architecture & enterprise security).
2. **Step 2 — Audit (Read-Only):** Inspect the project and classify each checked item:
   - `PASS` — Properly implemented and verified.
   - `MISSING` — Needed for the selected stage, not present or weak.
   - `N/A` — Does not apply to this stack or feature set.
   - `DEFER` — Belongs to a later stage (avoid over-engineering).
3. **Step 3 — Ask, Then Fix:** Prioritize `MISSING` items (Security & Backups → Reliability → Performance → UI/UX → Scalability). **Wait for user approval** before editing code, installing packages, changing infrastructure, or running migrations.
4. **Step 4 — Verify:** After each approved fix, run the relevant check/test and mark manual infra items (WAF, DDoS, CDN, HTTP/3, backups, PITR, multi-region, DR drills) as **UNVERIFIED (manual infra step)**.

---

## Audit Report Format

> **Production Readiness Audit — [Stage 1 / 2 / 3]**
> - **Stack detected:** [framework, DB, hosting]
> - **Summary:** `X PASS` · `Y MISSING` · `Z N/A` · `W DEFER`
>
> | # | Item | Category | Stage | Why It Matters | Proposed Fix |
> |---:|---|---|---:|---|---|
>
> **Passed / N/A / Deferred:** short bullet summary.
>
> *Ready to fix the MISSING items above? Tell me which numbers to apply (or "all Stage 1").*

---

## Guardrails
- Never add **CQRS, database sharding, distributed locks, multi-region, service discovery, saga pattern, transactional outbox, CDC, or BFF** to a small app unless real traffic or architecture needs require it.
- Reuse existing libraries, auth, ORM, and design system before adding new packages.
- Never silently install packages, rotate secrets, run destructive DB migrations, or deploy live infrastructure.
