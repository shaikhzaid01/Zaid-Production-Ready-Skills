---
name: production-readiness-ui-ux
version: 3.1.0
description: >-
  Standalone 43-item production UI/UX checklist (Parts 1-8, Stages 1-3): skeletons, CLS, responsive, container queries, 400% zoom reflow, empty/error states, form errors, autofill, click feedback, optimistic UI, dark mode, toasts, undo, design tokens, contrast, keyboard nav, dialog focus restore, breadcrumbs, reduced motion, deep links, Ctrl+K, chart summaries, saved views, i18n/RTL, notification prefs, drafts, offline mode, version history, inbox, live presence. Audits read-only first and asks permission before fixing.
---

# UI / UX Checklist (43 Items)

Cover **Stage 1** core states and responsiveness on every screen. Add **Stage 2** polish before launch. Add **Stage 3** "Premium UI" features only where they genuinely help your users.

---

## Stage 1 — MVP / Day 1 (Clean, Usable Basics)

1. **Add skeleton loaders** *(Part 1 #8)* — Show subtle placeholder shapes while data loads so the app feels faster and calmer than blank screens or spinners.
   - *Check / Fix:* Replace abrupt blank loading states on main views with layout-matching skeleton placeholders.
2. **Prevent layout shifts (CLS)** *(Part 1 #10)* — Reserve width/height for images, embeds, and async blocks so buttons do not jump while loading.
   - *Check / Fix:* Set explicit `width`/`height` or `aspect-ratio` on media and avoid injecting banners above loaded content.
3. **Make layouts responsive** *(Part 1 #11)* — Every screen should work cleanly on mobile, tablet, and desktop without horizontal overflow or cut-off controls.
   - *Check / Fix:* Test key flows at mobile (~375px), tablet (~768px), and desktop (~1280px+) widths.
4. **Create proper empty states** *(Part 1 #12)* — When a list has zero items, explain why and give a clear next action instead of showing a blank box.
   - *Check / Fix:* Add friendly empty states with a short message and primary CTA (e.g., "Create your first project").
5. **Show clear form errors** *(Part 2 #7)* — Tell users *which* field failed and *how* to fix it right beside the input (plus accessible error summary).
   - *Check / Fix:* Bind inline validation messages to fields (`aria-describedby` / `aria-invalid`) and preserve typed input.
6. **Add feedback on button clicks** *(Part 3 #6)* — Every click should immediately show active/loading/disabled state so users know their action registered.
   - *Check / Fix:* Show pending state/spinner on async buttons and prevent accidental double submission.

---

## Stage 2 — Pre-Launch (Polished & Accessible UX)

7. **Add optimistic UI** *(Part 1 #9)* — Update UI instantly on low-risk actions (likes, toggles, bookmarks) and cleanly roll back with an error message if the server fails.
   - *Check / Fix:* Apply optimistic state only where rollback is simple and safe (never for payments or irreversible deletes).
8. **Add smooth page transitions** *(Part 1 #13)* — Subtle, fast transitions help users follow navigation without feeling jarring or sluggish.
   - *Check / Fix:* Use lightweight CSS/View Transitions (under ~200–300ms) respecting `prefers-reduced-motion`.
9. **Add a dark mode** *(Part 2 #5)* — Support light/dark themes using shared semantic tokens and save user preference (respecting OS default).
   - *Check / Fix:* Define theme CSS variables, verify contrast in both modes, and prevent flash of wrong theme on reload.
10. **Add toast messages** *(Part 2 #6)* — Show brief, non-blocking confirmation or error notifications for actions (saved, copied, deleted).
    - *Check / Fix:* Use an accessible toast container (`aria-live="polite"`) with auto-dismiss and manual close.
11. **Add an undo button** *(Part 2 #8)* — Let users reverse common actions (delete item, archive, move) for a few seconds — often better UX than constant confirm dialogs.
    - *Check / Fix:* Implement soft-delete or delayed commit with an "Undo" action inside the toast.
12. **Add error states with retry** *(Part 3 #5)* — When an API call fails, show a clear message and a working Retry button instead of spinning forever.
    - *Check / Fix:* Render graceful inline/section error states wired to refetch logic.
13. **Use shared design tokens** *(Part 3 #7)* — Centralize colors, spacing, typography, radii, and shadows instead of scattering random hex codes across files.
    - *Check / Fix:* Store tokens in CSS variables or theme config and reuse existing design-system components.
14. **Improve the colour contrast** *(Part 3 #8)* — Ensure text, icons, and buttons are readable for all users (target WCAG AA: 4.5:1 normal text, 3:1 large text).
    - *Check / Fix:* Audit low-contrast muted text, placeholders, and badges; darken/lighten pairs until compliant.
15. **Add keyboard navigation** *(Part 3 #9)* — Users must be able to reach and operate buttons, menus, modals, and forms with `Tab`, `Enter`, `Space`, and `Esc`.
    - *Check / Fix:* Use semantic HTML (`<button>`, `<a>`), keep visible focus rings, trap focus in modals, and support `Esc` to dismiss.
16. **Respect reduced motion** *(Part 3 #10)* — Some users experience dizziness from heavy animations.
    - *Check / Fix:* Wrap non-essential motion in `@media (prefers-reduced-motion: reduce)` to disable or minimize animations.
17. **Keep the scroll position** *(Part 3 #11)* — When navigating back from a detail page to a list, restore the user's previous scroll spot.
    - *Check / Fix:* Enable framework scroll restoration or store/restore scroll offset per route key.
18. **Add deep links to every screen** *(Part 4 #27)* — Every meaningful view, tab, modal, or filter state should have a shareable URL that survives refresh.
    - *Check / Fix:* Sync active filters, pagination, and tabs to URL query/path params.
19. **Warn about unsaved changes** *(Part 5 #24)* — Prevent users from losing long form edits when accidentally closing a tab or clicking away.
    - *Check / Fix:* Track form dirty state and prompt on route navigation and `beforeunload`.
20. **Say why a button is disabled** *(Part 5 #25)* — Never leave users guessing why they cannot click "Submit" or "Save".
    - *Check / Fix:* Add concise helper text or accessible tooltip explaining the missing requirement.
21. **Add breadcrumbs to my pages** *(Part 6 #23)* — Show where the user is inside deep hierarchies so jumping back up takes one click.
    - *Check / Fix:* Render semantic `<nav aria-label="Breadcrumb">` trails on nested detail/settings pages (mark current page with `aria-current="page"`).
22. **Restore focus after a dialog** *(Part 6 #24)* — When a modal or dialog closes, return keyboard focus to the exact button or link that opened it so keyboard/screen-reader users do not lose their place.
    - *Check / Fix:* Capture `document.activeElement` on open and call `.focus()` on close (or use an accessible dialog primitive that handles it automatically).
23. **Use container queries** *(Part 7 #11)* — Let reusable cards, widgets, and sidebars adapt to their *parent container* width instead of only the whole screen width.
    - *Check / Fix:* Mark flexible wrapper regions with `container-type: inline-size` and replace brittle viewport-only breakpoints with `@container` rules where components reuse across layouts.
24. **Test my pages at 400% zoom** *(Part 7 #12)* — Ensure low-vision users can read and operate your app at 400% browser zoom (~320px CSS width) without overlapping text or horizontal scrolling (WCAG 2.1 Reflow).
    - *Check / Fix:* Zoom key pages to 400% (1280px viewport), fix fixed widths/heights and clipped modals/sticky headers, and verify all primary actions stay reachable.
25. **Turn on autofill in my forms** *(Part 8 #10)* — Add proper `autocomplete` attributes so browsers and password managers fill login, signup, checkout, and profile forms accurately in one tap.
    - *Check / Fix:* Set semantic `type`, `name`, `inputMode`, and standard `autocomplete` tokens (`email`, `username`, `current-password`, `new-password`, `one-time-code`, `name`, `tel`, `postal-code`) and never disable autofill on login forms.

---

## Stage 3 — Premium UI / Power-User Features

26. **Add a `Ctrl+K` command palette** *(Part 4 #21)* — Give power users instant keyboard search to jump between pages and trigger actions.
    - *Check / Fix:* Add a modal palette bound to `Cmd/Ctrl+K` with arrow-key navigation and fuzzy filtering.
27. **Add an onboarding tour** *(Part 4 #22)* — Help first-time users understand the core flow quickly without overwhelming them with walls of text.
    - *Check / Fix:* Build a short, skippable 2–4 step checklist/spotlight and remember completion per user.
28. **Hide the advanced options** *(Part 4 #23)* — Progressive disclosure keeps default forms simple while tucking rare settings behind an "Advanced" toggle.
    - *Check / Fix:* Collapse non-essential configuration into expandable sections with sensible defaults.
29. **Autosave and restore drafts** *(Part 4 #24)* — Automatically save unfinished posts/forms locally (or server-side) and offer to restore after refresh/crash.
    - *Check / Fix:* Debounce draft writes (never storing secrets/passwords), show "Draft saved" status, and clear on submit.
30. **Break long forms into steps** *(Part 4 #25)* — Split large forms into short, digestible steps with a progress indicator and per-step validation.
    - *Check / Fix:* Group related fields into logical wizard steps while keeping back/next navigation safe.
31. **Add filters to search** *(Part 4 #26)* — Let users narrow large datasets by status, date, category, or owner with clear active-filter chips and a "Reset" button.
    - *Check / Fix:* Mirror filters in URL query params so filtered views are shareable.
32. **Add tooltips to the buttons** *(Part 4 #28)* — Label icon-only buttons clearly so users immediately understand what they do.
    - *Check / Fix:* Add accessible `aria-label` plus short hover/focus tooltips (never hiding critical instructions solely in hover).
33. **Add bulk actions** *(Part 4 #29)* — Allow selecting multiple rows to delete, archive, export, or update status in one go.
    - *Check / Fix:* Add select-all/per-row checkboxes, a floating action bar, confirmation for destructive bulk actions, and server batch validation.
34. **Show dates and money by country** *(Part 4 #30)* — Format dates, numbers, and currencies using the user's locale and correct timezone instead of hardcoded formats.
    - *Check / Fix:* Use standard `Intl.DateTimeFormat` / `Intl.NumberFormat` (keeping exact decimal math on backend).
35. **Add an offline mode** *(Part 5 #23)* — Keep basic reading or queued drafts working when internet drops briefly, and show clear offline status.
    - *Check / Fix:* Detect network state, cache safe assets/reads (service worker/IndexedDB), and sync safely on reconnect.
36. **Add a version history** *(Part 5 #26)* — Let users see past revisions of important documents/settings and restore an earlier version.
    - *Check / Fix:* Store immutable snapshots with author/timestamp and provide diff preview + restore action.
37. **Add a notification inbox** *(Part 5 #27)* — Collect important events in one in-app list with unread badge, mark-as-read, and link to the relevant item.
    - *Check / Fix:* Persist notifications with read timestamps, pagination, and mute/preference controls.
38. **Let users arrange the dashboard** *(Part 5 #28)* — Let power users reorder, hide, or resize widgets and save their layout.
    - *Check / Fix:* Persist widget layout JSON per user with a simple "Reset to default" option.
39. **Add saved views to my tables** *(Part 6 #25)* — Let repeat users save custom combinations of filters, sort order, and visible columns for one-click access.
    - *Check / Fix:* Persist view presets per user/team (JSON config) with rename, default, and delete controls.
40. **Support many languages (i18n / RTL)** *(Part 6 #26)* — Externalize UI strings into translation files so adding languages does not require rewriting components.
    - *Check / Fix:* Use an i18n library, CSS logical properties (`margin-inline-start`) for RTL support, and avoid concatenating translated sentences.
41. **Add notification preferences** *(Part 6 #27)* — Let users choose which alerts arrive via email, push, SMS, or in-app (keeping critical security/billing alerts always enabled).
    - *Check / Fix:* Build a per-event × per-channel toggle table enforced server-side before dispatching messages.
42. **Show who is editing right now** *(Part 6 #28)* — Display live presence indicators on collaborative records so two users do not accidentally overwrite each other's work.
    - *Check / Fix:* Track active viewers/editors via WebSocket/heartbeat TTL and show avatars or an "Editing now" warning badge.
43. **Write a summary on every chart** *(Part 8 #9)* — Pair every chart or graph with a short, plain-language takeaway (and accessible text/table summary) so users and screen readers grasp the key trend immediately.
    - *Check / Fix:* Add a 1-line insight caption above/below each chart plus `aria-label` / `aria-describedby` (or a toggleable data table) summarizing the headline numbers.

---

## Deep Verification Rules (UI/UX Red Flags & Proof — NO CSS-Only `PASS`!)
- **Do NOT rush:** Audit **one screen/flow at a time** in small batches (5–8 items per batch). Finish every applicable item before producing the final summary.
- **Code reading is NOT enough for visual checks.** Whenever a live URL/dev server is available, open and inspect the **rendered UI** (browser/screenshot) at:
  - Mobile (`375px`), Tablet (`768px`), Desktop (`1280px`), and **400% zoom reflow** (`~320px`).
  - If you cannot run or open a live UI, **never** mark visual items (`responsive`, `CLS`, `contrast`, `alignment`, `transitions`, `400% zoom`) as `PASS` — mark them **`UNVERIFIED (no live browser preview)`**.
- **Real-world visual & interaction red flags (check EVERY one):**
  - **Images & media:** oversized/stretched/cut-off images, missing `max-width: 100%` / `object-cover` / explicit `aspect-ratio`, blurry thumbnails.
  - **Layout & alignment:** horizontal scrollbar, overlapping text, misaligned icons/labels, inconsistent padding/spacing, elements not properly centered where expected.
  - **Buttons & controls:** inconsistent height/radius/style across the same screen, weak tap targets (<44px on mobile), disabled button with no explanation, missing click/loading feedback.
  - **Color & typography:** poor contrast, clashing/unbalanced colors, unreadable muted text or badges in light/dark mode.
  - **Click & overlay behavior:** dropdowns/popovers/menus opening far away from the trigger button or clipped off-screen, modals not centered, missing `Esc` close, focus not restored after dialog closes.
- **Evidence Gate (5 statuses):**
  - `PASS` requires exact `file:line` **AND** live screenshot/browser observation for visual items.
  - `MISSING` = confirmed visual, layout, UX, or accessibility defect (describe the exact element & what looks wrong).
  - `UNVERIFIED` = could not inspect live rendered UI or real user flow (state why).
  - `N/A` / `DEFER` = genuinely not applicable or later stage.

## Standalone Workflow (Audit First, Fix Only After Approval)
1. **Audit (Read-Only):** Work thoroughly in batches through the selected stage (default: Stage 1–2; Stage 3 if requested). Auto-continue through all batches without waiting for the user to say "next".
2. **Report Practical Findings:** Include `PASS` (with proof), `MISSING`, `UNVERIFIED` (with reason), `N/A`/`DEFER`, and a **Top 5 Practical UI/UX Improvements** list (exact screen/element + what feels broken + concrete before/after fix).
3. **Wait for Approval:** Do **not** edit code, install packages, or alter styles until the user approves.
4. **Fix & Verify:** Implement approved fixes cleanly, re-check the live rendered UI (before/after screenshots when available), and mark untested visual states as `UNVERIFIED`.
