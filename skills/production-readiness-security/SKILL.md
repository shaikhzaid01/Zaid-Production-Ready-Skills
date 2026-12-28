---
name: production-readiness-security
version: 2.0.0
description: >-
  Standalone 35-item production security checklist (Stages 1-3): auth, Argon2id, secrets, RBAC, SQLi, rate limiting, CSRF/CSP/SSRF, uploads, 2FA, RLS, webhooks, WAF, mTLS, audit logs, passkeys. Audits read-only first and asks permission before fixing.
---

# Security Checklist (35 Items)

Always address **Stage 1** items before launch. Defer **Stage 3** enterprise controls until compliance, team size, or threat model requires them.

---

## Stage 1 â€” MVP / Day 1 (Must-Have Foundations)

1. **Hash passwords with Argon2id** *(Part 1 #14)* â€” Store passwords using Argon2id (or framework-recommended modern slow hash) so leaked DB hashes cannot be cracked easily.
   - *Check / Fix:* Inspect auth/user model; replace plain text, MD5, SHA, or weak hashes with Argon2id (unique salt per user).
2. **Keep API keys on the server** *(Part 1 #15)* â€” Never expose private API keys, secret tokens, or DB credentials in frontend code or Git.
   - *Check / Fix:* Search frontend code and repo for hardcoded keys; move secrets to server env vars and proxy calls through backend routes.
3. **Implement RBAC (Role-Based Access Control)** *(Part 1 #16)* â€” Enforce permissions (user, admin, editor) on the server, never only by hiding UI buttons.
   - *Check / Fix:* Verify middleware/policies check both login status and role/ownership on every protected route and API endpoint.
4. **Prevent SQL injection** *(Part 1 #17)* â€” Treat all user input as untrusted data, never raw SQL.
   - *Check / Fix:* Replace string-concatenated SQL with parameterized queries or safe ORM query builders.
5. **Add rate limiting** *(Part 1 #18)* â€” Limit requests per IP/user on login, OTP, signup, search, and expensive APIs to block brute-force and abuse.
   - *Check / Fix:* Add framework/gateway rate limiter middleware with proper `429 Too Many Requests` responses.
6. **Configure secure cookies** *(Part 1 #19)* â€” Protect session/auth cookies from theft and tampering.
   - *Check / Fix:* Set `HttpOnly`, `Secure` (HTTPS), and `SameSite=Lax` or `Strict` on auth cookies.
7. **Validate inputs on the server** *(Part 3 #14)* â€” Client-side validation is only UX; always validate type, length, format, and allowed values on the backend.
   - *Check / Fix:* Add schema/request validators on every write endpoint and reject unexpected fields.
8. **Force HTTPS everywhere** *(Part 3 #18)* â€” Encrypt all traffic between users and your server so credentials and data cannot be intercepted.
   - *Check / Fix:* Redirect HTTP to HTTPS at the host/proxy layer and enable HSTS header.
9. **Check upload type and size** *(Part 3 #16)* â€” Prevent malicious or oversized file uploads from crashing or compromising your server.
   - *Check / Fix:* Allowlist MIME types/extensions, enforce max file size, rename stored files safely, and never execute uploaded files.

---

## Stage 2 â€” Pre-Launch (Hardened App Security)

10. **Add two-factor login (2FA)** *(Part 2 #9)* â€” Require a second factor (TOTP app/passkey) for admins and optionally all users to protect compromised passwords.
    - *Check / Fix:* Integrate TOTP/MFA flow with recovery codes stored securely hashed.
11. **Turn on row-level security (RLS)** *(Part 2 #10)* â€” Enforce tenant/user ownership directly inside the database so a missed `WHERE` clause cannot leak another user's rows.
    - *Check / Fix:* Enable RLS policies (e.g., Postgres/Supabase) or strict scoped query filters for multi-tenant tables.
12. **Verify webhook signatures** *(Part 2 #11)* â€” Confirm incoming webhooks truly come from the payment/provider service, not an attacker.
    - *Check / Fix:* Verify HMAC/provider signature on the raw request body using constant-time comparison and reject expired timestamps.
13. **Keep dependencies updated** *(Part 2 #12)* â€” Outdated libraries contain known security holes.
    - *Check / Fix:* Run package audit (`npm audit`, `composer audit`, `pip-audit`) and plan safe, minimal updates (never blind major upgrades).
14. **Add CSRF protection** *(Part 3 #12)* â€” Block cross-site websites from triggering state-changing requests using a logged-in user's cookies.
    - *Check / Fix:* Enable framework CSRF tokens and `SameSite` cookies on all cookie-authenticated POST/PUT/PATCH/DELETE routes.
15. **Set up CSP headers** *(Part 3 #13)* â€” Content Security Policy restricts which scripts, styles, and frames can run, reducing XSS damage.
    - *Check / Fix:* Send strict `Content-Security-Policy` headers (plus `X-Content-Type-Options: nosniff` and frame protections).
16. **Rotate refresh tokens** *(Part 3 #15)* â€” Issuing a new refresh token on each use and invalidating the old one stops stolen-token replay.
    - *Check / Fix:* Store hashed refresh tokens server-side; revoke token family if a reused token is detected.
17. **Make reset links work once** *(Part 3 #17)* â€” Password reset and magic links must expire quickly and become invalid right after one use.
    - *Check / Fix:* Use cryptographically random tokens stored hashed with short TTL (e.g., 15â€“30 min) and mark used immediately.
18. **Block SSRF in link requests** *(Part 4 #3)* â€” When your server fetches user-supplied URLs (avatars, webhooks, previews), block internal/private networks and cloud metadata IPs.
    - *Check / Fix:* Allowlist schemes (`https`), resolve DNS and block private/loopback/link-local ranges (`127.0.0.0/8`, `10.0.0.0/8`, `169.254.169.254`), and disable unsafe redirects.
19. **Use signed URLs that expire** *(Part 4 #6)* â€” Never expose private user documents via permanent public URLs.
    - *Check / Fix:* Generate short-lived pre-signed download/upload URLs after verifying user authorization.
20. **Give every login error one text** *(Part 4 #7)* â€” Show a generic message like "Invalid email or password" so attackers cannot discover which emails exist.
    - *Check / Fix:* Use identical error text and consistent timing for wrong email, wrong password, or unverified account where appropriate.
21. **Show all logged-in devices** *(Part 4 #8)* â€” Let users inspect active sessions (device, location/time) and revoke any suspicious session.
    - *Check / Fix:* Track active sessions/tokens in DB and add a "Log out this device / all devices" screen.
22. **Scan my code for secrets** *(Part 5 #2)* â€” Catch accidentally committed API keys, tokens, or `.env` files before they reach production.
    - *Check / Fix:* Add `.env` to `.gitignore` and run secret scanning (e.g., gitleaks / GitHub secret scanning) in pre-commit or CI.
23. **Give services minimum access (Least Privilege)** *(Part 5 #6)* â€” Each app, worker, or DB user should have only the exact permissions it needs.
    - *Check / Fix:* Replace admin/root DB users and wildcard IAM roles with narrowly scoped credentials.

---

## Stage 3 â€” Scale / Enterprise Security

24. **Add a firewall (WAF)** *(Part 4 #1)* â€” Filter common web attacks (SQLi/XSS patterns, bad bots) before traffic reaches your app.
    - *Check / Fix:* Enable managed WAF rules at CDN/edge layer (Cloudflare, AWS WAF) and tune false positives.
25. **Add DDoS protection** *(Part 4 #2)* â€” Keep the app reachable during volumetric or flood attacks.
    - *Check / Fix:* Route public traffic through DDoS-protected edge/CDN with rate limits and origin IP hidden.
26. **Encrypt sensitive data fields** *(Part 4 #4)* â€” Encrypt high-risk PII/secrets (IDs, bank info, provider tokens) at the application/field level in addition to disk encryption.
    - *Check / Fix:* Use authenticated encryption (e.g., AES-256-GCM / KMS) with keys stored outside the DB.
27. **Use mTLS between services** *(Part 4 #5)* â€” Mutual TLS ensures internal microservices authenticate both client and server certificates.
    - *Check / Fix:* Configure service mesh or reverse-proxy mTLS certificates with automated renewal.
28. **Put an access gateway on admin** *(Part 4 #9)* â€” Hide admin panels behind VPN, Zero-Trust gateway, IP allowlist, and strong SSO/MFA.
    - *Check / Fix:* Move `/admin` behind an access proxy (e.g., Cloudflare Access / VPN) so it is never directly open to the public internet.
29. **Restrict outgoing traffic (Egress Control)** *(Part 4 #10)* â€” Prevent compromised servers from sending stolen data to arbitrary external hosts.
    - *Check / Fix:* Configure firewall/security-group egress allowlists for only required external APIs and package hosts.
30. **Keep a tamper-proof audit log** *(Part 4 #11)* â€” Record who did what and when for critical actions (role changes, payouts, deletes, exports) so history cannot be altered.
    - *Check / Fix:* Write append-only logs (separate store/permissions, no secrets/PII payloads) with actor, action, target, and timestamp.
31. **Add passkeys to my app** *(Part 5 #1)* â€” Offer phishing-resistant WebAuthn/passkey login for better security and faster UX.
    - *Check / Fix:* Integrate a maintained WebAuthn library supporting registration, login, and fallback recovery.
32. **Scan uploads for malware** *(Part 5 #3)* â€” Automatically scan user-uploaded files before making them downloadable to other users.
    - *Check / Fix:* Upload to quarantine storage, scan asynchronously (e.g., ClamAV / cloud AV API), then promote clean files.
33. **Sign my container images** *(Part 5 #4)* â€” Verify only trusted, untampered Docker images run in production.
    - *Check / Fix:* Sign CI build outputs (e.g., Sigstore/cosign) and enforce signature verification at deploy time.
34. **Rotate the encryption keys** *(Part 5 #5)* â€” Regularly rotating keys limits damage if an old key leaks.
    - *Check / Fix:* Use versioned key IDs (`kid`) via KMS with a documented re-encryption/decryption migration path.
35. **Add bot detection** *(Part 5 #7)* â€” Block automated scraping, credential stuffing, and fake signups without hurting real users.
    - *Check / Fix:* Add invisible/managed bot checks (e.g., Turnstile/reCAPTCHA) on signup, login, and high-abuse forms.

---

## Standalone Workflow (Audit First, Fix Only After Approval)
1. **Audit (Read-Only):** Check every item for the chosen stage (default: Stage 1–2 for normal apps; Stage 3 only if requested or traffic justifies it). Report `PASS`, `MISSING`, `N/A`, or `DEFER`.
2. **Wait for Approval:** List prioritized `MISSING` items with why they matter and the proposed fix. Do **not** edit code, install packages, run migrations, or touch infra until the user approves.
3. **Fix & Verify:** Implement approved items cleanly using existing repo tools, run relevant checks/tests, and mark manual infra items as `UNVERIFIED (manual infra step)`.