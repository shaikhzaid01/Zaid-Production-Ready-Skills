---
name: production-readiness-performance
version: 3.1.0
description: >-
  Standalone 27-item production performance checklist (Parts 1-8, Stages 1-3): debounce, lazy-load, fetchpriority, WebP, pagination, N+1, indexes, Redis, Brotli, CDN, code splitting, Core Web Vitals budgets, unused JS/CSS removal, content-visibility, idle-time tasks, transform/opacity animations, IndexedDB for big client data, pooling, browser cache, parallel calls, virtual scroll, HTTP/3, ETags, batch writes, EXPLAIN ANALYZE. Audits read-only first and asks permission before fixing.
---

# Performance Checklist (27 Items)

Fix slow queries and oversized assets early. Add Redis, CDNs, HTTP/3, and advanced optimizations when measurement shows they help.

---

## Stage 1 — MVP / Day 1 (High-Impact, Low-Effort Wins)

1. **Debounce the search box** *(Part 1 #2)* — Wait ~300ms after the user stops typing before firing a search request, skip queries under 2 characters, and cancel older in-flight calls (`AbortController`). Note: debounce runs on the client only — anyone can hit the API directly, so also cache popular searches and rate-limit the search API on the server. *(Debounce = wait until user stops, send last; Throttle = send first, block briefly.)*
   - *Check / Fix:* Add ~300ms debounce, min length (2+ chars), and `AbortController` cancellation on search inputs; pair with server-side caching and rate limiting.
2. **Lazy-load the images** *(Part 1 #3)* — Load off-screen images only when the user scrolls near them so the first paint is fast.
   - *Check / Fix:* Add `loading="lazy"` on below-the-fold images (keep hero/LCP image eager).
3. **Convert photos to WebP** *(Part 1 #4)* — Modern formats like WebP/AVIF shrink image size dramatically with similar visual quality.
   - *Check / Fix:* Convert static/uploaded images to WebP/AVIF (or enable CDN/framework automatic optimization).
4. **Paginate the API results** *(Part 1 #5)* — Never return unbounded database tables in one response.
   - *Check / Fix:* Enforce default + max page limits using offset or cursor pagination.
5. **Fix the N+1 queries** *(Part 1 #6)* — Avoid running 1 query per row inside a loop; eager-load or join related records in batches.
   - *Check / Fix:* Inspect query logs on list endpoints and replace per-item queries with eager loading (`with()`, `include`, `JOIN`).
6. **Add database indexes** *(Part 2 #2)* — Speed up frequent `WHERE`, `JOIN`, and `ORDER BY` queries without scanning entire tables.
   - *Check / Fix:* Add targeted indexes matching real query patterns (avoid over-indexing write-heavy tables).
7. **Load the main photo first (`fetchpriority="high"`)** *(Part 6 #20)* — Tell the browser to prioritize your above-the-fold hero/LCP image so the page appears complete faster.
   - *Check / Fix:* Add `fetchpriority="high"` (and remove `loading="lazy"`) on the single main LCP image per page.

---

## Stage 2 — Pre-Launch (Production Speed)

8. **Add Redis caching to my app** *(Part 1 #1)* — Cache expensive, frequently read data in memory instead of hitting the DB on every request.
   - *Check / Fix:* Add Redis (or framework cache) for hot read paths with explicit TTLs and safe cache invalidation.
9. **Enable Brotli compression** *(Part 1 #7)* — Compress HTML, CSS, JS, and JSON responses (with gzip fallback) to reduce transfer size.
   - *Check / Fix:* Enable Brotli on your CDN, reverse proxy (Nginx/Caddy), or hosting platform.
10. **Put my app on a CDN** *(Part 2 #1)* — Serve static assets (JS, CSS, images, fonts) from edge servers close to users worldwide.
    - *Check / Fix:* Place a CDN in front of static assets with immutable hashed filenames and long cache headers.
11. **Split my code by page** *(Part 2 #3)* — Do not make users download the JavaScript for the entire app just to open the home page.
    - *Check / Fix:* Use route-level dynamic imports/code splitting (lazy routes/chunks) and check bundle size.
12. **Add connection pooling** *(Part 2 #4)* — Reuse open DB connections instead of paying handshake overhead on every request (critical for serverless).
    - *Check / Fix:* Configure ORM pool limits or a pooler (PgBouncer/RDS Proxy) sized for your DB max connections.
13. **Add browser caching to my app** *(Part 3 #1)* — Tell browsers how long they can safely reuse static files and safe GET responses.
    - *Check / Fix:* Set `Cache-Control` headers (long immutable for hashed assets; `no-store` for private/sensitive responses).
14. **Run API calls in parallel** *(Part 3 #2)* — Independent requests should run at the same time instead of waiting in a waterfall.
    - *Check / Fix:* Replace sequential `await` chains with `Promise.all` / `Promise.allSettled` (or concurrent server calls).
15. **Add virtual scrolling to lists** *(Part 3 #3)* — When rendering thousands of rows, render only visible items so scrolling stays smooth.
    - *Check / Fix:* Use a virtualization library (e.g., TanStack Virtual / react-window) on very large lists/tables.
16. **Prevent duplicate API requests** *(Part 3 #4)* — Avoid firing the exact same GET/POST request multiple times on re-renders or double-clicks.
    - *Check / Fix:* Deduplicate in-flight requests (React Query/SWR/AbortController) and disable submit buttons while pending.
17. **Set Core Web Vitals budgets** *(Part 6 #19)* — Keep pages fast over time by setting numeric limits for LCP, INP, CLS, and JS bundle size.
    - *Check / Fix:* Add Lighthouse CI or bundler size-limit budgets so regressions show up before deploy.
18. **Remove unused JS and CSS** *(Part 6 #21)* — Dead code, unused libraries, and unpurged CSS slow parsing and downloads on mobile devices.
    - *Check / Fix:* Enable tree-shaking and CSS purging, audit with bundle analyzer/DevTools Coverage, and drop unused dependencies.
19. **Use `content-visibility: auto`** *(Part 7 #9)* — Let the browser skip layout and painting work for off-screen sections until the user scrolls near them.
    - *Check / Fix:* Add `content-visibility: auto` paired with `contain-intrinsic-size` on heavy below-the-fold sections (test scroll height and find-in-page).
20. **Run small jobs in idle time** *(Part 7 #10)* — Keep clicks, typing, and scrolling snappy by deferring non-urgent client work until the browser main thread is idle.
    - *Check / Fix:* Schedule low-priority tasks (analytics batching, prefetching, formatting) with `requestIdleCallback` plus a safe fallback timeout.
21. **Animate only with `transform` (and `opacity`)** *(Part 8 #7)* — Animating layout properties (`top`, `left`, `width`, `height`, `margin`) triggers expensive reflows and janky frames; `transform` and `opacity` run smoothly on the GPU compositor.
    - *Check / Fix:* Audit CSS transitions/keyframes and JS animations; replace layout-triggering properties with `transform` and `opacity` (and respect `prefers-reduced-motion`).

---

## Stage 3 — Scale / Measured Optimizations

22. **Add ETags to my API** *(Part 5 #19)* — Let clients send `If-None-Match` so unchanged resources return tiny `304 Not Modified` responses.
    - *Check / Fix:* Generate weak/strong ETags on cacheable GET endpoints and short-circuit matching requests.
23. **Cancel outdated requests** *(Part 5 #20)* — If a user changes filters or navigates away, cancel stale API calls so old responses never overwrite new UI.
    - *Check / Fix:* Pass `AbortController` signal into fetches and abort on unmount or new query.
24. **Batch the database writes** *(Part 5 #21)* — Insert or update many rows in a single batched query instead of hundreds of individual round-trips.
    - *Check / Fix:* Use bulk insert/upsert methods in safe chunk sizes (e.g., 100–1000 rows per batch).
25. **Run `EXPLAIN ANALYZE` on queries** *(Part 5 #22)* — Measure real DB query plans to catch sequential scans, bad joins, and slow sorts with proof.
    - *Check / Fix:* Run `EXPLAIN ANALYZE` on your slowest endpoints (on staging/read replica) and optimize based on actual evidence.
26. **Turn on HTTP/3** *(Part 6 #22)* — HTTP/3 (QUIC) cuts connection latency and handles packet loss much better on mobile networks.
    - *Check / Fix:* Enable HTTP/3 at your CDN or reverse proxy (with HTTP/2 fallback) and verify `alt-svc` response headers.
27. **Keep big data in IndexedDB** *(Part 8 #8)* — Only when storing large datasets in the browser: `localStorage` is synchronous, blocks the main thread, and caps around ~5 MB, whereas `IndexedDB` is async and handles large offline/cached datasets smoothly.
    - *Check / Fix:* Only needed if your app stores large client-side datasets; move heavy cached records/drafts out of `localStorage` into `IndexedDB` (never storing raw secrets/tokens).

---

## Deep Verification Rules (Performance Red Flags & Proof)
- **Do NOT rush:** Check items in small batches (5–8 items per batch). Inspect real queries, loops, assets, bundles, and headers — never guess `PASS` from config files alone.
- **Concrete checks to run (read-only where available):**
  - **Images & media:** check real file sizes/formats (flag oversized PNG/JPG, missing `width`/`height`, `loading="lazy"` wrongly placed on hero/LCP image, missing `fetchpriority="high"`).
  - **Search & API:** check debounce (~300ms), min 2 chars, `AbortController`, pagination caps, duplicate/waterfall `await` chains, and server-side rate-limit/cache.
  - **Database:** trace ORM queries inside loops (N+1), unbounded `SELECT` calls, and missing indexes on real `WHERE`/`JOIN`/`ORDER BY` columns.
  - **Bundle & delivery:** inspect build output/bundle sizes, unused JS/CSS, code splitting, and check `Cache-Control` / Brotli / HTTP/3 headers if live.
- **Evidence Gate (5 statuses):**
  - `PASS` requires exact `file:line`, measured file/bundle size, query plan, or HTTP header proof.
  - `MISSING` = confirmed bottleneck, oversized asset, N+1 loop, or missing optimization.
  - `UNVERIFIED` = cannot measure without live server, prod-like DB, CDN, or bundle build (state why).
  - `N/A` / `DEFER` = genuinely not applicable or later stage.

## Standalone Workflow (Audit First, Fix Only After Approval)
1. **Audit (Read-Only):** Work thoroughly in batches through the selected stage (default: Stage 1–2; Stage 3 if requested). Auto-continue through all batches without waiting for the user to say "next".
2. **Report Practical Findings:** Include `PASS` (with proof), `MISSING`, `UNVERIFIED` (with reason), `N/A`/`DEFER`, and a **Top 5 Practical Performance Improvements** list (exact file/query/asset + impact + concrete before/after fix).
3. **Wait for Approval:** Do **not** edit code, install packages, run migrations, or touch infra until the user approves.
4. **Fix & Verify:** Implement approved fixes cleanly, measure/verify the result where possible, and mark manual infra items (CDN, Brotli, HTTP/3) as `UNVERIFIED (manual infra step)`.
