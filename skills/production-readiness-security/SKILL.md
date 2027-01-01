---
name: production-readiness-security
version: 3.1.0
description: >-
  Standalone 46-item production security checklist (Parts 1-8, Stages 1-3): auth, step-up login, safe login redirects, Argon2id, PKCE, field-level permissions, secrets, RBAC, SQLi, rate limiting, cookies, CORS, log redaction, zip-bomb limits, SAST/DAST, SBOM, CSRF/CSP/SSRF, uploads, 2FA, RLS, webhooks, WAF, mTLS, audit logs, passkeys. Audits read-only first and asks permission before fixing.
---

# Security Checklist (46 Items)

Always address **Stage 1** items before launch. Defer **Stage 3** enterprise controls until compliance, team size, or threat model requires them.

---

## Stage 1 — MVP / Day 1 (Must-Have Foundations)

1. **Hash passwords with Argon2id** *(Part 1 #14)* — Store passwords using Argon2id (or framework-recommended modern slow hash) so leaked DB hashes cannot be cracked easily.
   - *Check / Fix:* Inspect auth/user model; replace plain text, MD5, SHA, or weak hashes with Argon2id (unique salt per user).
2. **Keep API keys on the server** *(Part 1 #15)* — Never expose private API keys, secret tokens, or DB credentials in frontend code or Git.
   - *Check / Fix:* Search frontend code and repo for hardcoded keys; move secrets to server env vars and proxy calls through backend routes.
3. **Implement RBAC (Role-Based Access Control)** *(Part 1 #16)* — Enforce permissions (user, admin, editor) on the server, never only by hiding UI buttons.
   - *Check / Fix:* Verify middleware/policies check both login status and role/ownership on every protected route and API endpoint.
4. **Prevent SQL injection** *(Part 1 #17)* — Treat all user input as untrusted data, never raw SQL.
   - *Check / Fix:* Replace string-concatenated SQL with parameterized queries or safe ORM query builders.
5. **Add rate limiting** *(Part 1 #18)* — Limit requests per IP/user on login, OTP, signup, search, and expensive APIs to block brute-force and abuse.
   - *Check / Fix:* Add framework/gateway rate limiter middleware with proper `429 Too Many Requests` responses.
6. **Configure secure cookies** *(Part 1 #19)* — Protect session/auth cookies from theft and tampering.
   - *Check / Fix:* Set `HttpOnly`, `Secure` (HTTPS), and `SameSite=Lax` or `Strict` on auth cookies.
7. **Validate inputs on the server** *(Part 3 #14)* — Client-side validation is only UX; always validate type, length, format, and allowed values on the backend.
   - *Check / Fix:* Add schema/request validators on every write endpoint and reject unexpected fields.
8. **Force HTTPS everywhere** *(Part 3 #18)* — Encrypt all traffic between users and your server so credentials and data cannot be intercepted.
   - *Check / Fix:* Redirect HTTP to HTTPS at the host/proxy layer and enable HSTS header.
9. **Check upload type and size** *(Part 3 #16)* — Prevent malicious or oversized file uploads from crashing or compromising your server.
   - *Check / Fix:* Allowlist MIME types/extensions, enforce max file size, rename stored files safely, and never execute uploaded files.
10. **Allow only my sites in CORS** *(Part 6 #3)* — Restrict Cross-Origin Resource Sharing to your exact trusted origins instead of `*` on authenticated APIs. Note: CORS only blocks browsers, so still enforce login/auth checks on every API endpoint.
    - *Check / Fix:* Configure an explicit origin allowlist (no wildcard with credentials) and verify non-browser requests still require auth.
11. **Hide passwords in my logs** *(Part 6 #5)* — Never print passwords, OTPs, tokens, API keys, cookies, or raw payment payloads into application logs.
    - *Check / Fix:* Add central log redaction/scrubbing for sensitive keys (`password`, `token`, `authorization`, `cookie`, `secret`, `cvv`) and test error logs.
12. **Check permission on every field (Mass Assignment / BOPLA)** *(Part 7 #2)* — Checking only route access is not enough; attackers can inject extra fields like `role: "admin"`, `balance: 9999`, or `is_verified: true`.
    - *Check / Fix:* Use strict DTO/schema allowlists (never bind raw request bodies directly to DB models) and enforce per-field permissions on both reads and writes.
13. **Allow only my own login links (Open Redirect protection)** *(Part 8 #2)* — After login or OAuth, redirect users only to your own trusted site/paths so attackers cannot abuse your login URL to phish users to an external site.
    - *Check / Fix:* Validate `next`, `redirect`, or `callbackUrl` parameters against relative paths (`/` without `//`) or an explicit allowlist of your own origins.

---

## Stage 2 — Pre-Launch (Hardened App Security)

14. **Add two-factor login (2FA)** *(Part 2 #9)* — Require a second factor (TOTP app/passkey) for admins and optionally all users to protect compromised passwords.
    - *Check / Fix:* Integrate TOTP/MFA flow with recovery codes stored securely hashed.
15. **Turn on row-level security (RLS)** *(Part 2 #10)* — Enforce tenant/user ownership directly inside the database so a missed `WHERE` clause cannot leak another user's rows.
    - *Check / Fix:* Enable RLS policies (e.g., Postgres/Supabase) or strict scoped query filters for multi-tenant tables.
16. **Verify webhook signatures** *(Part 2 #11)* — Confirm incoming webhooks truly come from the payment/provider service, not an attacker.
    - *Check / Fix:* Verify HMAC/provider signature on the raw request body using constant-time comparison and reject expired timestamps.
17. **Keep dependencies updated** *(Part 2 #12)* — Outdated libraries contain known security holes.
    - *Check / Fix:* Run package audit (`npm audit`, `composer audit`, `pip-audit`) and plan safe, minimal updates (never blind major upgrades).
18. **Add CSRF protection** *(Part 3 #12)* — Block cross-site websites from triggering state-changing requests using a logged-in user's cookies.
    - *Check / Fix:* Enable framework CSRF tokens and `SameSite` cookies on all cookie-authenticated POST/PUT/PATCH/DELETE routes.
19. **Set up CSP headers** *(Part 3 #13)* — Content Security Policy restricts which scripts, styles, and frames can run, reducing XSS damage.
    - *Check / Fix:* Send strict `Content-Security-Policy` headers (plus `X-Content-Type-Options: nosniff` and frame protections).
20. **Rotate refresh tokens** *(Part 3 #15)* — Issuing a new refresh token on each use and invalidating the old one stops stolen-token replay.
    - *Check / Fix:* Store hashed refresh tokens server-side; revoke token family if a reused token is detected.
21. **Make reset links work once** *(Part 3 #17)* — Password reset and magic links must expire quickly and become invalid right after one use.
    - *Check / Fix:* Use cryptographically random tokens stored hashed with short TTL (e.g., 15–30 min) and mark used immediately.
22. **Block SSRF in link requests** *(Part 4 #3)* — When your server fetches user-supplied URLs (avatars, webhooks, previews), block internal/private networks and cloud metadata IPs.
    - *Check / Fix:* Allowlist schemes (`https`), resolve DNS and block private/loopback/link-local ranges (`127.0.0.0/8`, `10.0.0.0/8`, `169.254.169.254`), and disable unsafe redirects.
23. **Use signed URLs that expire** *(Part 4 #6)* — Never expose private user documents via permanent public URLs.
    - *Check / Fix:* Generate short-lived pre-signed download/upload URLs after verifying user authorization.
24. **Give every login error one text** *(Part 4 #7)* — Show a generic message like "Invalid email or password" so attackers cannot discover which emails exist.
    - *Check / Fix:* Use identical error text and consistent timing for wrong email, wrong password, or unverified account where appropriate.
25. **Show all logged-in devices** *(Part 4 #8)* — Let users inspect active sessions (device, location/time) and revoke any suspicious session.
    - *Check / Fix:* Track active sessions/tokens in DB and add a "Log out this device / all devices" screen.
26. **Scan my code for secrets** *(Part 5 #2)* — Catch accidentally committed API keys, tokens, or `.env` files before they reach production.
    - *Check / Fix:* Add `.env` to `.gitignore` and run secret scanning (e.g., gitleaks / GitHub secret scanning) in pre-commit or CI.
27. **Give services minimum access (Least Privilege)** *(Part 5 #6)* — Each app, worker, or DB user should have only the exact permissions it needs.
    - *Check / Fix:* Replace admin/root DB users and wildcard IAM roles with narrowly scoped credentials.
28. **Add SAST scans to my CI/CD** *(Part 6 #1)* — Static Application Security Testing catches dangerous code patterns (injection, XSS, unsafe crypto) automatically on pull requests.
    - *Check / Fix:* Add a SAST job in CI (e.g., Semgrep, CodeQL, or language linter security rules) and block critical findings before merge.
29. **Check webhook time and event ID** *(Part 6 #4)* — Stop replay attacks and duplicate side effects even when a webhook signature is valid.
    - *Check / Fix:* Reject webhooks whose timestamp is outside a tight window (e.g., 5 min) and store processed `event_id` values with a unique constraint to skip duplicates.
30. **Add PKCE to my login** *(Part 7 #1)* — Proof Key for Code Exchange (PKCE) prevents intercepted OAuth/OIDC authorization codes from being exchanged by an attacker.
    - *Check / Fix:* Enable `code_challenge` with `S256` and verify `code_verifier` on every OAuth/SSO login flow (web, SPA, and mobile).
31. **Limit the unzipped size (Zip Bomb protection)** *(Part 7 #3)* — A tiny 42 KB zip file can expand to petabytes and crash your server disk or memory during extraction.
    - *Check / Fix:* Stream-extract with hard caps on total uncompressed bytes, file count, compression ratio, and folder nesting; block path traversal (`../` zip-slip).
32. **Add step-up login to my app** *(Part 8 #1)* — Require re-entering the current password (or MFA/passkey) before sensitive actions like changing email, changing password, disabling 2FA, or initiating payouts.
    - *Check / Fix:* Enforce recent re-authentication (`reauth_at` within 5–10 min or `current_password` verification) on the server for sensitive account/billing mutations.

---

## Stage 3 — Scale / Enterprise Security

33. **Add a firewall (WAF)** *(Part 4 #1)* — Filter common web attacks (SQLi/XSS patterns, bad bots) before traffic reaches your app.
    - *Check / Fix:* Enable managed WAF rules at CDN/edge layer (Cloudflare, AWS WAF) and tune false positives.
34. **Add DDoS protection** *(Part 4 #2)* — Keep the app reachable during volumetric or flood attacks.
    - *Check / Fix:* Route public traffic through DDoS-protected edge/CDN with rate limits and origin IP hidden.
35. **Encrypt sensitive data fields** *(Part 4 #4)* — Encrypt high-risk PII/secrets (IDs, bank info, provider tokens) at the application/field level in addition to disk encryption.
    - *Check / Fix:* Use authenticated encryption (e.g., AES-256-GCM / KMS) with keys stored outside the DB.
36. **Use mTLS between services** *(Part 4 #5)* — Mutual TLS ensures internal microservices authenticate both client and server certificates.
    - *Check / Fix:* Configure service mesh or reverse-proxy mTLS certificates with automated renewal.
37. **Put an access gateway on admin** *(Part 4 #9)* — Hide admin panels behind VPN, Zero-Trust gateway, IP allowlist, and strong SSO/MFA.
    - *Check / Fix:* Move `/admin` behind an access proxy (e.g., Cloudflare Access / VPN) so it is never directly open to the public internet.
38. **Restrict outgoing traffic (Egress Control)** *(Part 4 #10)* — Prevent compromised servers from sending stolen data to arbitrary external hosts.
    - *Check / Fix:* Configure firewall/security-group egress allowlists for only required external APIs and package hosts.
39. **Keep a tamper-proof audit log** *(Part 4 #11)* — Record who did what and when for critical actions (role changes, payouts, deletes, exports) so history cannot be altered.
    - *Check / Fix:* Write append-only logs (separate store/permissions, no secrets/PII payloads) with actor, action, target, and timestamp.
40. **Add passkeys to my app** *(Part 5 #1)* — Offer phishing-resistant WebAuthn/passkey login for better security and faster UX.
    - *Check / Fix:* Integrate a maintained WebAuthn library supporting registration, login, and fallback recovery.
41. **Scan uploads for malware** *(Part 5 #3)* — Automatically scan user-uploaded files before making them downloadable to other users.
    - *Check / Fix:* Upload to quarantine storage, scan asynchronously (e.g., ClamAV / cloud AV API), then promote clean files.
42. **Sign my container images** *(Part 5 #4)* — Verify only trusted, untampered Docker images run in production.
    - *Check / Fix:* Sign CI build outputs (e.g., Sigstore/cosign) and enforce signature verification at deploy time.
43. **Rotate the encryption keys** *(Part 5 #5)* — Regularly rotating keys limits damage if an old key leaks.
    - *Check / Fix:* Use versioned key IDs (`kid`) via KMS with a documented re-encryption/decryption migration path.
44. **Add bot detection** *(Part 5 #7)* — Block automated scraping, credential stuffing, and fake signups without hurting real users.
    - *Check / Fix:* Add invisible/managed bot checks (e.g., Turnstile/reCAPTCHA) on signup, login, and high-abuse forms.
45. **Run DAST scans on staging** *(Part 6 #2)* — Dynamic Application Security Testing probes your running staging app from the outside to catch runtime misconfigurations and auth flaws.
    - *Check / Fix:* Run scheduled/pre-release DAST scans (e.g., OWASP ZAP) **only against isolated staging**, never production.
46. **Make an SBOM and scan packages** *(Part 6 #6)* — A Software Bill of Materials lists every library and transitive dependency so you can react fast to zero-day CVEs.
    - *Check / Fix:* Generate CycloneDX/SPDX SBOMs in CI (e.g., Syft) and scan them for vulnerabilities (e.g., Grype/Trivy).

---

## Deep Verification Rules (Security Red Flags & Proof)
- **Do NOT rush:** Check items in small batches (5–8 items per batch). Finish every applicable item before producing the final summary.
- **Inspect real routes & configs, not just one file:** Check *every* write/protected route for auth + RBAC + ownership (IDOR) + field allowlists (mass assignment like `role`, `is_admin`, `balance`).
- **Run targeted pattern checks** where safe (read-only): hardcoded keys/secrets, raw SQL string interpolation, wildcard CORS (`*` with credentials), missing cookie flags, unredacted `console.log`/logger calls, unsafe HTML sinks (`innerHTML`, `dangerouslySetInnerHTML`), URL fetches from user input (SSRF), and archive extraction without size limits.
- **Evidence Gate (5 statuses):**
  - `PASS` requires exact `file:line`, config snippet, or command/header output. **Never** mark `PASS` just because an auth package is installed.
  - `MISSING` = confirmed vulnerability, weak config, or unprotected route.
  - `UNVERIFIED` = cannot verify in repo (e.g., WAF, DDoS, cloud IAM, key rotation, DAST/staging scans, live HTTPS/HSTS headers).
  - `N/A` / `DEFER` = genuinely not applicable or later stage.

## Standalone Workflow (Audit First, Fix Only After Approval)
1. **Audit (Read-Only):** Work thoroughly in batches through the selected stage (default: Stage 1–2; Stage 3 if requested). Auto-continue through all batches without waiting for the user to say "next".
2. **Report Practical Findings:** Include `PASS` (with proof), `MISSING`, `UNVERIFIED` (with reason), `N/A`/`DEFER`, and a **Top 5 Practical Security Improvements** list (exact route/file + concrete before/after fix).
3. **Wait for Approval:** Do **not** edit code, install packages, run migrations, or touch infra until the user approves.
4. **Fix & Verify:** Implement approved fixes cleanly, re-test the exact failing case, and mark manual infra items as `UNVERIFIED (manual infra step)`.
