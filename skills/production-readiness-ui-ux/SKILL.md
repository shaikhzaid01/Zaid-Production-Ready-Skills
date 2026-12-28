---
name: production-readiness-ui-ux
version: 2.0.0
description: >-
  Standalone 33-item production UI/UX checklist (Stages 1-3): skeletons, CLS, responsive, empty/error states, form errors, click feedback, optimistic UI, dark mode, toasts, undo, design tokens, contrast, keyboard nav, reduced motion, deep links, Ctrl+K, drafts, offline mode, version history, inbox. Audits read-only first and asks permission before fixing.
---

# UI / UX Checklist (33 Items)

Cover **Stage 1** core states and responsiveness on every screen. Add **Stage 2** polish before launch. Add **Stage 3** "Premium UI" features only where they genuinely help your users.

---

## Stage 1 â€” MVP / Day 1 (Clean, Usable Basics)

1. **Add skeleton loaders** *(Part 1 #8)* â€” Show subtle placeholder shapes while data loads so the app feels faster and calmer than blank screens or spinners.
   - *Check / Fix:* Replace abrupt blank loading states on main views with layout-matching skeleton placeholders.
2. **Prevent layout shifts (CLS)** *(Part 1 #10)* â€” Reserve width/height for images, embeds, and async blocks so buttons do not jump while loading.
   - *Check / Fix:* Set explicit `width`/`height` or `aspect-ratio` on media and avoid injecting banners above loaded content.
3. **Make layouts responsive** *(Part 1 #11)* â€” Every screen should work cleanly on mobile, tablet, and desktop without horizontal overflow or cut-off controls.
   - *Check / Fix:* Test key flows at mobile (~375px), tablet (~768px), and desktop (~1280px+) widths.
4. **Create proper empty states** *(Part 1 #12)* â€” When a list has zero items, explain why and give a clear next action instead of showing a blank box.
   - *Check / Fix:* Add friendly empty states with a short message and primary CTA (e.g., "Create your first project").
5. **Show clear form errors** *(Part 2 #7)* â€” Tell users *which* field failed and *how* to fix it right beside the input (plus accessible error summary).
   - *Check / Fix:* Bind inline validation messages to fields (`aria-describedby` / `aria-invalid`) and preserve typed input.
6. **Add feedback on button clicks** *(Part 3 #6)* â€” Every click should immediately show active/loading/disabled state so users know their action registered.
   - *Check / Fix:* Show pending state/spinner on async buttons and prevent accidental double submission.

---

## Stage 2 â€” Pre-Launch (Polished & Accessible UX)

7. **Add optimistic UI** *(Part 1 #9)* â€” Update UI instantly on low-risk actions (likes, toggles, bookmarks) and cleanly roll back with an error message if the server fails.
   - *Check / Fix:* Apply optimistic state only where rollback is simple and safe (never for payments or irreversible deletes).
8. **Add smooth page transitions** *(Part 1 #13)* â€” Subtle, fast transitions help users follow navigation without feeling jarring or sluggish.
   - *Check / Fix:* Use lightweight CSS/View Transitions (under ~200â€“300ms) respecting `prefers-reduced-motion`.
9. **Add a dark mode** *(Part 2 #5)* â€” Support light/dark themes using shared semantic tokens and save user preference (respecting OS default).
   - *Check / Fix:* Define theme CSS variables, verify contrast in both modes, and prevent flash of wrong theme on reload.
10. **Add toast messages** *(Part 2 #6)* â€” Show brief, non-blocking confirmation or error notifications for actions (saved, copied, deleted).
    - *Check / Fix:* Use an accessible toast container (`aria-live="polite"`) with auto-dismiss and manual close.
11. **Add an undo button** *(Part 2 #8)* â€” Let users reverse common actions (delete item, archive, move) for a few seconds â€” often better UX than constant confirm dialogs.
    - *Check / Fix:* Implement soft-delete or delayed commit with an "Undo" action inside the toast.
12. **Add error states with retry** *(Part 3 #5)* â€” When an API call fails, show a clear message and a working Retry button instead of spinning forever.
    - *Check / Fix:* Render graceful inline/section error states wired to refetch logic.
13. **Use shared design tokens** *(Part 3 #7)* â€” Centralize colors, spacing, typography, radii, and shadows instead of scattering random hex codes across files.
    - *Check / Fix:* Store tokens in CSS variables or theme config and reuse existing design-system components.
14. **Improve the colour contrast** *(Part 3 #8)* â€” Ensure text, icons, and buttons are readable for all users (target WCAG AA: 4.5:1 normal text, 3:1 large text).
    - *Check / Fix:* Audit low-contrast muted text, placeholders, and badges; darken/lighten pairs until compliant.
15. **Add keyboard navigation** *(Part 3 #9)* â€” Users must be able to reach and operate buttons, menus, modals, and forms with `Tab`, `Enter`, `Space`, and `Esc`.
    - *Check / Fix:* Use semantic HTML (`<button>`, `<a>`), keep visible focus rings, trap focus in modals, and restore focus on close.
16. **Respect reduced motion** *(Part 3 #10)* â€” Some users experience dizziness from heavy animations.
    - *Check / Fix:* Wrap non-essential motion in `@media (prefers-reduced-motion: reduce)` to disable or minimize animations.
17. **Keep the scroll position** *(Part 3 #11)* â€” When navigating back from a detail page to a list, restore the user's previous scroll spot.
    - *Check / Fix:* Enable framework scroll restoration or store/restore scroll offset per route key.
18. **Add deep links to every screen** *(Part 4 #27)* â€” Every meaningful view, tab, modal, or filter state should have a shareable URL that survives refresh.
    - *Check / Fix:* Sync active filters, pagination, and tabs to URL query/path params.
19. **Warn about unsaved changes** *(Part 5 #24)* â€” Prevent users from losing long form edits when accidentally closing a tab or clicking away.
    - *Check / Fix:* Track form dirty state and prompt on route navigation and `beforeunload`.
20. **Say why a button is disabled** *(Part 5 #25)* â€” Never leave users guessing why they cannot click "Submit" or "Save".
    - *Check / Fix:* Add concise helper text or accessible tooltip explaining the missing requirement.

---

## Stage 3 â€” Premium UI / Power-User Features

21. **Add a `Ctrl+K` command palette** *(Part 4 #21)* â€” Give power users instant keyboard search to jump between pages and trigger actions.
    - *Check / Fix:* Add a modal palette bound to `Cmd/Ctrl+K` with arrow-key navigation and fuzzy filtering.
22. **Add an onboarding tour** *(Part 4 #22)* â€” Help first-time users understand the core flow quickly without overwhelming them with walls of text.
    - *Check / Fix:* Build a short, skippable 2â€“4 step checklist/spotlight and remember completion per user.
23. **Hide the advanced options** *(Part 4 #23)* â€” Progressive disclosure keeps default forms simple while tucking rare settings behind an "Advanced" toggle.
    - *Check / Fix:* Collapse non-essential configuration into expandable sections with sensible defaults.
24. **Autosave and restore drafts** *(Part 4 #24)* â€” Automatically save unfinished posts/forms locally (or server-side) and offer to restore after refresh/crash.
    - *Check / Fix:* Debounce draft writes (never storing secrets/passwords), show "Draft saved" status, and clear on submit.
25. **Break long forms into steps** *(Part 4 #25)* â€” Split large forms into short, digestible steps with a progress indicator and per-step validation.
    - *Check / Fix:* Group related fields into logical wizard steps while keeping back/next navigation safe.
26. **Add filters to search** *(Part 4 #26)* â€” Let users narrow large datasets by status, date, category, or owner with clear active-filter chips and a "Reset" button.
    - *Check / Fix:* Mirror filters in URL query params so filtered views are shareable.
27. **Add tooltips to the buttons** *(Part 4 #28)* â€” Label icon-only buttons clearly so users immediately understand what they do.
    - *Check / Fix:* Add accessible `aria-label` plus short hover/focus tooltips (never hiding critical instructions solely in hover).
28. **Add bulk actions** *(Part 4 #29)* â€” Allow selecting multiple rows to delete, archive, export, or update status in one go.
    - *Check / Fix:* Add select-all/per-row checkboxes, a floating action bar, confirmation for destructive bulk actions, and server batch validation.
29. **Show dates and money by country** *(Part 4 #30)* â€” Format dates, numbers, and currencies using the user's locale and correct timezone instead of hardcoded formats.
    - *Check / Fix:* Use standard `Intl.DateTimeFormat` / `Intl.NumberFormat` (keeping exact decimal math on backend).
30. **Add an offline mode** *(Part 5 #23)* â€” Keep basic reading or queued drafts working when internet drops briefly, and show clear offline status.
    - *Check / Fix:* Detect network state, cache safe assets/reads (service worker/IndexedDB), and sync safely on reconnect.
31. **Add a version history** *(Part 5 #26)* â€” Let users see past revisions of important documents/settings and restore an earlier version.
    - *Check / Fix:* Store immutable snapshots with author/timestamp and provide diff preview + restore action.
32. **Add a notification inbox** *(Part 5 #27)* â€” Collect important events in one in-app list with unread badge, mark-as-read, and link to the relevant item.
    - *Check / Fix:* Persist notifications with read timestamps, pagination, and mute/preference controls.
33. **Let users arrange the dashboard** *(Part 5 #28)* â€” Let power users reorder, hide, or resize widgets and save their layout.
    - *Check / Fix:* Persist widget layout JSON per user with a simple "Reset to default" option.

---

## Standalone Workflow (Audit First, Fix Only After Approval)
1. **Audit (Read-Only):** Check every item for the chosen stage (default: Stage 1–2 for normal apps; Stage 3 only if requested or traffic justifies it). Report `PASS`, `MISSING`, `N/A`, or `DEFER`.
2. **Wait for Approval:** List prioritized `MISSING` items with why they matter and the proposed fix. Do **not** edit code, install packages, run migrations, or touch infra until the user approves.
3. **Fix & Verify:** Implement approved items cleanly using existing repo tools, run relevant checks/tests, and mark manual infra items as `UNVERIFIED (manual infra step)`.