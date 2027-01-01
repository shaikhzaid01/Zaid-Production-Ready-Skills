---
name: production-readiness
version: 3.1.0
description: >-
  Master router for the 186-item production readiness suite (v3.1.0, Parts 1-8).
  Audits thoroughly one category at a time with strict proof rules (PASS,
  MISSING, UNVERIFIED, N/A, DEFER), auto-continues through all 5 categories
  without rushing or loading everything at once, reports practical real-world
  improvements, and waits for permission before applying any fixes.
---

# Production Readiness Suite — Master Router (v3.1.0, 186 Items)

## Deep Audit Rule: Take Your Time, One Category at a Time
Do **NOT** load all 5 sibling skills at once and do **NOT** rush a 176-item summary in one shallow pass.

- **Called directly (`production-readiness`, "is this production ready?", full launch audit):**
  Run **one category at a time** in this exact order:
  1. `1/5 Security` → read `../production-readiness-security/SKILL.md`
  2. `2/5 Reliability` → read `../production-readiness-reliability/SKILL.md`
  3. `3/5 Performance` → read `../production-readiness-performance/SKILL.md`
  4. `4/5 UI / UX` → read `../production-readiness-ui-ux/SKILL.md`
  5. `5/5 Scalability` → read `../production-readiness-scalability/SKILL.md`
  - Finish auditing the current category thoroughly (using its **Deep Verification Rules** and **Evidence Gate**), emit a brief progress checkpoint (`Completed X/5: <Category> — N PASS, N MISSING, N UNVERIFIED`), and **automatically move to the next category without waiting for the user to say "next"**.
  - Only pause for user approval **after** the complete audit report is finished (before making any code/infra changes).
- **Specific category requested (e.g., "only security", "only ui-ux"):** Load **only** that single sibling skill and audit it deeply in small batches (5–8 items per batch).

> *Tip for users:* For maximum multi-pass depth on large repos, run your audit prompt with `/boost`.

## Sibling Skills (Standalone — Zero Duplication)
Each sibling skill lives next to this folder (`../<skill-name>/SKILL.md`) and can also be installed and used on its own:

| Order | Category | Skill Name | Path | Items |
|---:|---|---|---|---:|
| 1 | **Security** | `production-readiness-security` | `../production-readiness-security/SKILL.md` | 46 |
| 2 | **Reliability** | `production-readiness-reliability` | `../production-readiness-reliability/SKILL.md` | 41 |
| 3 | **Performance** | `production-readiness-performance` | `../production-readiness-performance/SKILL.md` | 27 |
| 4 | **UI / UX** | `production-readiness-ui-ux` | `../production-readiness-ui-ux/SKILL.md` | 43 |
| 5 | **Scalability** | `production-readiness-scalability` | `../production-readiness-scalability/SKILL.md` | 29 |

*If a sibling skill file is missing because only `production-readiness` was installed, state clearly which skill folder is missing instead of guessing its items.*

---

## Mandatory Evidence Gate (5 Statuses — Zero Fake `PASS`)
Every item checked MUST use one of these 5 statuses:
- **`PASS`** — **Illegal without concrete proof** (exact `file:line`, command output, header/query check, or live browser/screenshot observation). Never guess `PASS` from a keyword or class name alone.
- **`MISSING`** — Confirmed gap, bug, or weak implementation found in code/runtime/config.
- **`UNVERIFIED`** — Could not be proven (e.g., no live browser preview, no DB access, cloud/infra setting not in repo, or test could not run). State **why** it is unverified.
- **`N/A`** — Truly does not apply to this stack or feature set.
- **`DEFER`** — Valid practice, but belongs to a later stage (avoid over-engineering).

---

## Stage Selection
- **Stage 1 — MVP / Day 1:** New app / prototype (Security S1, Backups & Timeouts, core Performance & UI/UX).
- **Stage 2 — Pre-Launch *(default)*:** Before shipping to real users (all Stage 1 + Stage 2 items; mark Stage 3 as `DEFER` unless requested or real traffic justifies them).
- **Stage 3 — Scale / Enterprise:** High traffic, strict SLAs, compliance, multi-team apps (full depth across all stages).

---

## Final Audit Report Format

> **Production Readiness Audit — [Stage 1 / 2 / 3]**
> - **Stack detected:** [framework, DB, hosting, live URL if tested]
> - **Summary:** `X PASS` · `Y MISSING` · `Z UNVERIFIED` · `A N/A` · `B DEFER`
>
> ### Missing & Critical Findings (Prioritized)
> | # | Item | Category | Stage | Evidence / Red Flag | Proposed Fix |
> |---:|---|---|---:|---|---|
>
> ### Top 5 Practical Improvements (Real-World Impact First)
> 1. **[Exact file / screen / route]** — What is broken or feels wrong right now → Concrete before/after fix.
> *(Up to 5 concrete, high-impact improvements — no vague textbook advice.)*
>
> ### Unverified / Passed / N/A / Deferred
> - **UNVERIFIED (reason):** ...
> - **PASS (with proof):** ...
> - **N/A / DEFER:** short summary.
>
> *Ready to fix the MISSING items above? Tell me which numbers to apply (or "all Stage 1").*

---

## Guardrails
- **Audit first, fix only after approval.** Never edit code, install packages, run migrations, rotate secrets, or deploy live infrastructure during an audit.
- Never add **CQRS, database sharding, distributed locks, multi-region, service discovery, saga pattern, transactional outbox, CDC, or BFF** to a small app unless real traffic or architecture needs require it.
- Reuse existing libraries, auth, ORM, and design system before adding new packages.
