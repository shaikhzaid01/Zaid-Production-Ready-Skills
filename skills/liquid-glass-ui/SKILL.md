---
name: liquid-glass-ui
version: 1.0.0
description: >-
  Standalone iPhone-grade Liquid Glass & physics micro-interaction UI skill to
  eliminate generic "AI slop" interfaces. Covers 10 tactile patterns: liquid
  glass tab pill, progressive header blur, morphing search bar, momentum
  projection, rubber-banding overscroll, tilt specular tracking, origin-aware
  menus, toggle squash-and-stretch, hold-to-confirm fill, and island morphing.
  Audits or implements with live browser verification and reduced-motion fallbacks.
---

# Liquid Glass UI — Anti-AI-Slop Craft Skill

Use this skill when building or upgrading a UI so it feels like a native iPhone / Apple-grade app instead of generic "AI slop" (flat boxes, linear fades, lifeless buttons, and fake glass over plain white backgrounds).

> **Golden Rule of Glass:** Glass only looks like glass when there is something behind it. **Never** apply glass effects over a plain white or flat blank page — layer them over rich photography, vibrant gradients, or scrolling content so refraction and blur are genuinely visible.

---

## The 10 Liquid Glass & Physics Patterns

### 1. Liquid Glass Tab Pill
- **Prompt / Goal:** *"Make the tab pill a clear glass lens that bends the icons as it slides."*
- **Implementation:**
  - Use a translucent pill (`backdrop-filter: blur(...) saturate(...)` + subtle inner highlight border + soft drop shadow) that glides between tabs with spring physics (`cubic-bezier` or spring solver).
  - Add subtle refraction/scale distortion (`transform: scaleX(...)`) during high-velocity travel and crisp icon tint/scale transitions as the lens passes over each icon.
  - Ensure rich content or a colored/textured dock sits underneath so the lens visibly refracts.

### 2. Progressive Header Blur
- **Prompt / Goal:** *"Blur the header from 0 to 20px, stronger near the top edge."*
- **Implementation:**
  - Instead of a harsh hard-edged sticky bar, stack layered `backdrop-filter` steps or use CSS `mask-image: linear-gradient(to bottom, black 0%, transparent 100%)` over a `backdrop-filter: blur(20px)` layer.
  - Keep the blur strongest at the top edge (`20px`) and smoothly feather down to `0px` where content enters.
  - Add a subtle top-edge hairline/gradient tint for contrast in both light and dark modes.

### 3. Search Expand & Tab Shrink
- **Prompt / Goal:** *"Morph the search button into the search bar, shrink the tabs to one."*
- **Implementation:**
  - Animate a shared-layout transition (FLIP / Framer Motion `layoutId` / View Transitions) where the compact search icon expands smoothly into the full search input while neighboring tab items collapse cleanly into a single back/pill button.
  - Auto-focus the search input once expanded and support `Esc` or the collapsed pill to morph back.

### 4. Momentum Projection
- **Prompt / Goal:** *"Use my flick's speed to decide which card it lands on."*
- **Implementation:**
  - On swipe/drag end, read pointer velocity ($v$) and project the resting position using natural deceleration ($x_{\text{projected}} = x + v \cdot \tau$) before snapping to the nearest card/detent.
  - Drive the snap with a spring initialized with the release velocity so fast flicks skip multiple cards naturally instead of feeling stuck.

### 5. Rubber Banding
- **Prompt / Goal:** *"Past the edge, pull at half speed, then spring back when I let go."*
- **Implementation:**
  - When dragging past scroll/carousel boundaries, apply progressive resistance (e.g., `0.5x` or logarithmic damping `d / (1 + c * |d|)`) so the edge stretches softly instead of hitting a dead brick wall.
  - On release, spring smoothly back to `0` offset. Never break native vertical page scroll while handling horizontal rubber-banding.

### 6. Specular Tracking
- **Prompt / Goal:** *"Move the glass highlight with the phone's tilt sensor."*
- **Implementation:**
  - Listen to `DeviceOrientationEvent` (`beta` / `gamma`) on mobile (requesting permission cleanly on iOS where required) to shift a radial specular sheen/border highlight across the glass surface.
  - **Desktop / no-sensor fallback:** Track pointer/mouse position gently over the card so desktop users still feel the living glass reflection.
  - Clamp angles and smooth updates via `requestAnimationFrame` + CSS custom properties (`--gx`, `--gy`) so no React re-renders fire per frame.

### 7. Origin-Aware Menu
- **Prompt / Goal:** *"Grow the menu out of the button I tapped, and close back into it."*
- **Implementation:**
  - Compute `transform-origin` dynamically from the tapped trigger button's bounding rect (e.g., `top right`, `bottom left`, or exact pixel offset).
  - Scale and fade (`transform: scale(0.85) -> scale(1)`, `opacity: 0 -> 1`) out of the trigger on open, and reverse back into the exact trigger on close (`Esc`, outside click, or item select).
  - Restore keyboard focus to the trigger button when the menu closes.

### 8. Toggle Squash & Stretch
- **Prompt / Goal:** *"Squash and stretch the switch knob like a drop while it slides."*
- **Implementation:**
  - When toggling a switch, briefly elongate the knob along the travel axis (`scaleX(1.22) scaleY(0.88)`) mid-flight, then settle back to a crisp circle (`scale(1)`) with a subtle overshoot spring.
  - Keep `<input type="checkbox" role="switch">` semantics and keyboard (`Space`) support intact.

### 9. Hold to Confirm
- **Prompt / Goal:** *"Fill Book while I hold it for 1s. Letting go early drains it."*
- **Implementation:**
  - On `pointerdown` (and `keydown` `Space`/`Enter`), smoothly fill a progress wash/ring inside the button over `1000ms` using `transform: scaleX(...)` or `clip-path` / SVG `stroke-dashoffset`.
  - On early `pointerup` / `pointerleave` / `pointercancel`, cancel the timer and smoothly drain the fill back to `0%` without firing the action.
  - Show clear label + `aria-live` feedback when confirmed (and allow a safe click-confirm fallback if `prefers-reduced-motion` or assistive tech requires it).

### 10. Island Morph
- **Prompt / Goal:** *"After booking, grow the island into a live card, then shrink it back."*
- **Implementation:**
  - Use a persistent top/floating pill ("island") that smoothly expands its width, height, and border-radius via spring physics into a live status card (e.g., booking confirmed, timer, live progress) after an action completes.
  - Auto-collapse or let the user tap to shrink back into a compact live-status pill without blocking the rest of the screen.

---

## Anti-AI-Slop Guardrails (Mandatory)

1. **No glass on plain white:** Always verify there is rich imagery, color gradients, or layered UI behind every glass surface. If the background is flat white/solid, add depth or use a clean solid/elevated surface instead of muddy fake glass.
2. **GPU-only animation:** Animate **only** `transform`, `opacity`, `clip-path`, or CSS variables driving gradients/filters — never `top`, `left`, `width`, `height`, or `margin` in 60fps loops.
3. **Reduced motion (`prefers-reduced-motion: reduce`):** Replace spring/squash/morph travel with fast, calm opacity/crossfade transitions (`<=150ms`) when reduced motion is enabled.
4. **Touch & keyboard parity:** Every gesture (flick, rubber band, hold-to-confirm, tilt) must have a clean fallback for mouse, keyboard (`Tab`/`Enter`/`Space`/`Esc`), and screen readers.
5. **Honest verification:** Never claim animations "feel smooth" or glass "looks great" from CSS alone — inspect the live rendered UI in a browser across mobile (`375px`) and desktop (`1280px`) (or mark `UNVERIFIED` if no live preview is available).

---

## Workflow

1. **Check the canvas first:** Verify what sits behind the glass (photo, gradient, scrolling feed). Fix flat white backgrounds before adding glass.
2. **Pick only the patterns that fit:** Do not cram all 10 into one screen; apply the ones that elevate the actual flow (navigation, search, cards, confirmations).
3. **Implement with CSS variables + spring physics:** Keep frame updates off the React/JS render cycle (`requestAnimationFrame` + CSS vars / `transform`).
4. **Verify live:** Check light/dark contrast, `375px` mobile touch behavior, `Esc`/focus behavior, and `prefers-reduced-motion`.
