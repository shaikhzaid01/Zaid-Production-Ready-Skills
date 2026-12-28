# Performance Checklist (19 Items)

Fix slow queries and oversized assets early. Add Redis, CDNs, and advanced optimizations when measurement shows they help.

---

## Stage 1 — MVP / Day 1 (High-Impact, Low-Effort Wins)

1. **Debounce the search box** *(Part 1 #2)* — Wait ~250–400ms after the user stops typing before firing a search API request.
   - *Check / Fix:* Debounce search input handlers to cut wasted API calls and flicker.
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

---

## Stage 2 — Pre-Launch (Production Speed)

7. **Add Redis caching to my app** *(Part 1 #1)* — Cache expensive, frequently read data in memory instead of hitting the DB on every request.
   - *Check / Fix:* Add Redis (or framework cache) for hot read paths with explicit TTLs and safe cache invalidation.
8. **Enable Brotli compression** *(Part 1 #7)* — Compress HTML, CSS, JS, and JSON responses (with gzip fallback) to reduce transfer size.
   - *Check / Fix:* Enable Brotli on your CDN, reverse proxy (Nginx/Caddy), or hosting platform.
9. **Put my app on a CDN** *(Part 2 #1)* — Serve static assets (JS, CSS, images, fonts) from edge servers close to users worldwide.
   - *Check / Fix:* Place a CDN in front of static assets with immutable hashed filenames and long cache headers.
10. **Split my code by page** *(Part 2 #3)* — Do not make users download the JavaScript for the entire app just to open the home page.
    - *Check / Fix:* Use route-level dynamic imports/code splitting (lazy routes/chunks) and check bundle size.
11. **Add connection pooling** *(Part 2 #4)* — Reuse open DB connections instead of paying handshake overhead on every request (critical for serverless).
    - *Check / Fix:* Configure ORM pool limits or a pooler (PgBouncer/RDS Proxy) sized for your DB max connections.
12. **Add browser caching to my app** *(Part 3 #1)* — Tell browsers how long they can safely reuse static files and safe GET responses.
    - *Check / Fix:* Set `Cache-Control` headers (long immutable for hashed assets; `no-store` for private/sensitive responses).
13. **Run API calls in parallel** *(Part 3 #2)* — Independent requests should run at the same time instead of waiting in a waterfall.
    - *Check / Fix:* Replace sequential `await` chains with `Promise.all` / `Promise.allSettled` (or concurrent server calls).
14. **Add virtual scrolling to lists** *(Part 3 #3)* — When rendering thousands of rows, render only visible items so scrolling stays smooth.
    - *Check / Fix:* Use a virtualization library (e.g., TanStack Virtual / react-window) on very large lists/tables.
15. **Prevent duplicate API requests** *(Part 3 #4)* — Avoid firing the exact same GET/POST request multiple times on re-renders or double-clicks.
    - *Check / Fix:* Deduplicate in-flight requests (React Query/SWR/AbortController) and disable submit buttons while pending.

---

## Stage 3 — Scale / Measured Optimizations

16. **Add ETags to my API** *(Part 5 #19)* — Let clients send `If-None-Match` so unchanged resources return tiny `304 Not Modified` responses.
    - *Check / Fix:* Generate weak/strong ETags on cacheable GET endpoints and short-circuit matching requests.
17. **Cancel outdated requests** *(Part 5 #20)* — If a user changes filters or navigates away, cancel stale API calls so old responses never overwrite new UI.
    - *Check / Fix:* Pass `AbortController` signal into fetches and abort on unmount or new query.
18. **Batch the database writes** *(Part 5 #21)* — Insert or update many rows in a single batched query instead of hundreds of individual round-trips.
    - *Check / Fix:* Use bulk insert/upsert methods in safe chunk sizes (e.g., 100–1000 rows per batch).
19. **Run `EXPLAIN ANALYZE` on queries** *(Part 5 #22)* — Measure real DB query plans to catch sequential scans, bad joins, and slow sorts with proof.
    - *Check / Fix:* Run `EXPLAIN ANALYZE` on your slowest endpoints (on staging/read replica) and optimize based on actual evidence.
