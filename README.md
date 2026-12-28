# Zaid Production-Ready Skills

A complete, modular **136-item production readiness skill** for AI coding agents (Antigravity, Gemini CLI, Claude Code, and any tool supporting `SKILL.md` skills).

Instead of dumping all 136 items into every prompt and over-engineering small apps, this skill uses **3 clear stages** and a **2-step workflow**:
1. **Audit first** — Checks only the relevant stage and reports `PASS`, `MISSING`, `N/A`, or `DEFER`.
2. **Fix after approval** — Explains what is missing and waits for your explicit `yes` before implementing and verifying fixes.

---

## What's Inside

```text
skills/
└── production-readiness/
    ├── SKILL.md                    # Main router: stages, progressive loading, Audit -> Fix flow
    └── references/
        ├── security.md             # 35 SECURE items (Parts 1–5)
        ├── reliability.md          # 31 RELIABLE items (Parts 1–5)
        ├── performance.md          # 19 FAST items (Parts 1–5)
        ├── ui-ux.md                # 33 LOOKS GOOD + PREMIUM UI items (Parts 1–5)
        └── scalability.md          # 18 SCALABLE items (Parts 1–5)
```

**Total:** 136 items across all 5 categories — each item has a clear 1–2 line meaning, how to check it, and how to fix it.

---

## 3 Stages (Do Not Add Everything on Day 1)

| Stage | When to Use | What Gets Checked |
|---|---|---|
| **Stage 1: MVP / Day 1** | Building a new app or prototype | Core security, automated backups, basic speed & UX |
| **Stage 2: Pre-Launch** | Before deploying to real users | Full launch security, error tracking, health checks, indexes, UI polish, integration tests |
| **Stage 3: Scale / Enterprise** | High traffic, many users, multi-team apps | CQRS, sharding, multi-region, mTLS, WAF/DDoS, chaos testing, power-user UI |

> Rule of thumb: Never add **CQRS, sharding, distributed locks, multi-region, or service discovery** to a small app unless real traffic requires it.

---

## How to Install in Your Agent

Clone this repo first:

```bash
git clone https://github.com/shaikhzaid01/Zaid-Production-Ready-Skills.git
```

Then copy the `skills/production-readiness` folder into your agent's global skills folder:

- **Antigravity (Windows):**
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
- **Project-only (for one repo):**
  Copy `production-readiness` into `.agents/skills/production-readiness` (Antigravity) or `.claude/skills/production-readiness` (Claude Code) inside your project root.

---

## How to Use (Example Prompts)

Just mention production readiness, launch audit, or the skill name:

- **Stage 1 (New app / MVP):**
  > "Use `production-readiness` skill in **Stage 1 (MVP)** mode to audit this project."
- **Stage 2 (Before launch):**
  > "Is project ko production-ready check karo (**Stage 2: Pre-Launch**). Pehle report do, mere yes ke baad fix karna."
- **Single category check:**
  > "Run only the **security** check from `production-readiness` on this app."
- **Stage 3 (Growing app):**
  > "Run a **Stage 3 (Scale)** audit using `production-readiness` — tell me what we actually need now vs later."

---

## License

Licensed under the **Apache License 2.0** (see `LICENSE`). Free to use, copy, modify, and share with attribution.
