---
name: production-readiness-performance
version: 2.0.0
description: >-
  Standalone 19-item production performance checklist (Stages 1-3): debounce, lazy-load, WebP, pagination, N+1, indexes, Redis, Brotli, CDN, code splitting, pooling, browser cache, parallel calls, virtual scroll, ETags, batch writes, EXPLAIN ANALYZE. Audits read-only first and asks permission before fixing.
---

# Performance Checklist (19 Items)

Fix slow queries and oversized assets early. Add Redis, CDNs, and advanced optimizations when measurement shows they help.

---

## Stage 1 â€” MVP / Day 1 (High-Impact, Low-Effort Wins)

1. **Debounce the search box** *(Part 1 #2)* â€” Wait ~250â€“400ms after the user stops typing before firing a search API request.
   - *Check / Fix:* Debounce search input handlers to cut wasted API calls and flicker.
2. **Lazy-load the images** *(Part 1 #3)* â€” Load off-screen images only when the user scrolls near them so the first paint is fast.
   - *Check / Fix:* Add `loading="lazy"` on below-the-fold images (keep hero/LCP image eager).
3. **Convert photos to WebP** *(Part 1 #4)* â€” Modern formats like WebP/AVIF shrink image size dramatically with similar visual quality.
   - *Check / Fix:* Convert static/uploaded images to WebP/AVIF (or enable CDN/framework automatic optimization).
4. **Paginate the API results** *(Part 1 #5)* â€” Never return unbounded database tables in one response.
   - *Check / Fix:* Enforce default + max page limits using offset or cursor pagination.
5. **Fix the N+1 queries** *(Part 1 #6)* â€” Avoid running 1 query per row inside a loop; eager-load or join related records in batches.
   - *Check / Fix:* Inspect query logs on list endpoints and replace per-item queries with eager loading (`with()`, `include`, `JOIN`).
6. **Add database indexes** *(Part 2 #2)* â€” Speed up frequent `WHERE`, `JOIN`, and `ORDER BY` queries without scanning entire tables.
   - *Check / Fix:* Add targeted indexes matching real query patterns (avoid over-indexing write-heavy tables).

---

## Stage 2 â€” Pre-Launch (Production Speed)

7. **Add Redis caching to my app** *(Part 1 #1)* â€” Cache expensive, frequently read data in memory instead of hitting the DB on every request.
   - *Check / Fix:* Add Redis (or framework cache) for hot read paths with explicit TTLs and safe cache invalidation.
8. **Enable Brotli compression** *(Part 1 #7)* â€” Compress HTML, CSS, JS, and JSON responses (with gzip fallback) to reduce transfer size.
   - *Check / Fix:* Enable Brotli on your CDN, reverse proxy (Nginx/Caddy), or hosting platform.
9. **Put my app on a CDN** *(Part 2 #1)* â€” Serve static assets (JS, CSS, images, fonts) from edge servers close to users worldwide.
   - *Check / Fix:* Place a CDN in front of static assets with immutable hashed filenames and long cache headers.
10. **Split my code by page** *(Part 2 #3)* â€” Do not make users download the JavaScript for the entire app just to open the home page.
    - *Check / Fix:* Use route-level dynamic imports/code splitting (lazy routes/chunks) and check bundle size.
11. **Add connection pooling** *(Part 2 #4)* â€” Reuse open DB connections instead of paying handshake overhead on every request (critical for serverless).
    - *Check / Fix:* Configure ORM pool limits or a pooler (PgBouncer/RDS Proxy) sized for your DB max connections.
12. **Add browser caching to my app** *(Part 3 #1)* â€” Tell browsers how long they can safely reuse static files and safe GET responses.
    - *Check / Fix:* Set `Cache-Control` headers (long immutable for hashed assets; `no-store` for private/sensitive responses).
13. **Run API calls in parallel** *(Part 3 #2)* â€” Independent requests should run at the same time instead of waiting in a waterfall.
    - *Check / Fix:* Replace sequential `await` chains with `Promise.all` / `Promise.allSettled` (or concurrent server calls).
14. **Add virtual scrolling to lists** *(Part 3 #3)* â€” When rendering thousands of rows, render only visible items so scrolling stays smooth.
    - *Check / Fix:* Use a virtualization library (e.g., TanStack Virtual / react-window) on very large lists/tables.
15. **Prevent duplicate API requests** *(Part 3 #4)* â€” Avoid firing the exact same GET/POST request multiple times on re-renders or double-clicks.
    - *Check / Fix:* Deduplicate in-flight requests (React Query/SWR/AbortController) and disable submit buttons while pending.

---

## Stage 3 â€” Scale / Measured Optimizations

16. **Add ETags to my API** *(Part 5 #19)* â€” Let clients send `If-None-Match` so unchanged resources return tiny `304 Not Modified` responses.
    - *Check / Fix:* Generate weak/strong ETags on cacheable GET endpoints and short-circuit matching requests.
17. **Cancel outdated requests** *(Part 5 #20)* â€” If a user changes filters or navigates away, cancel stale API calls so old responses never overwrite new UI.
    - *Check / Fix:* Pass `AbortController` signal into fetches and abort on unmount or new query.
18. **Batch the database writes** *(Part 5 #21)* â€” Insert or update many rows in a single batched query instead of hundreds of individual round-trips.
    - *Check / Fix:* Use bulk insert/upsert methods in safe chunk sizes (e.g., 100â€“1000 rows per batch).
19. **Run `EXPLAIN ANALYZE` on queries** *(Part 5 #22)* â€” Measure real DB query plans to catch sequential scans, bad joins, and slow sorts with proof.
    - *Check / Fix:* Run `EXPLAIN ANALYZE` on your slowest endpoints (on staging/read replica) and optimize based on actual evidence.

---

## Standalone Workflow (Audit First, Fix Only After Approval)
1. **Audit (Read-Only):** Check every item for the chosen stage (default: Stage 1–2 for normal apps; Stage 3 only if requested or traffic justifies it). Report `PASS`, `MISSING`, `N/A`, or `DEFER`.
2. **Wait for Approval:** List prioritized `MISSING` items with why they matter and the proposed fix. Do **not** edit code, install packages, run migrations, or touch infra until the user approves.
3. **Fix & Verify:** Implement approved items cleanly using existing repo tools, run relevant checks/tests, and mark manual infra items as `UNVERIFIED (manual infra step)`.