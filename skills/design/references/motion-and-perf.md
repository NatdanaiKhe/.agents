# Stack, Motion Choreography, Dark Mode & Performance

---

## 1. Default Stack & State Rules
- **Framework:** React / Next.js (Server Components by default). Any component using Motion, scroll listeners, or pointer physics MUST be an isolated leaf with `'use client'`.
- **Styling:** Tailwind v4 (`@tailwindcss/postcss` or Vite plugin, not legacy `tailwindcss` PostCSS plugin).
- **Fonts:** `next/font` or self-hosted `@font-face` + `font-display: swap`. Never `<link>` Google Fonts in production.
- **Dependency Verification:** Check `package.json` before importing any 3rd-party library; output the install command if missing.
- **Continuous State:** **NEVER** use `useState` for mouse position, scroll progress, or pointer physics. Use Motion's `useMotionValue` / `useTransform` / `useScroll`.

---

## 2. Motion Choreography & Library Choice
- **Motion (`motion/react`):** Default for UI, Bento, and state-change motion.
- **GSAP + ScrollTrigger:** For full-page scrolltelling / pin-and-scrub. Isolate in dedicated leaf components with `gsap.context()` + `ctx.revert()` cleanup.
- **NEVER mix GSAP / Three.js with Motion in the same component tree.**
- **Motivated Motion:** Every animation must communicate hierarchy, storytelling, feedback, or state transition. Max 1 horizontal marquee per page.
- **Motion claimed = motion shown:** If `MOTION_INTENSITY > 4`, actually animate hero entry, scroll reveals, and CTA hover physics.

### Forbidden Animation Patterns
- `window.addEventListener("scroll", ...)` (banned — use `useScroll()`, `ScrollTrigger`, `IntersectionObserver`, or CSS `animation-timeline: view()`).
- Animating `top`, `left`, `width`, or `height` (animate **only** `transform` and `opacity`).
- `backdrop-blur` or grain/noise overlays on scrolling containers (apply only to fixed/sticky elements or `fixed inset-0 pointer-events-none` pseudo-elements).
- Custom `requestAnimationFrame` loops touching React state.

### Canonical Skeletons

**Scroll-Reveal Stagger (`motion/react`):**
```tsx
"use client";
import { motion, useReducedMotion } from "motion/react";

export function RevealStagger({ items }: { items: string[] }) {
  const reduce = useReducedMotion();
  return (
    <ul className="grid gap-6">
      {items.map((item, i) => (
        <motion.li
          key={item}
          initial={reduce ? false : { opacity: 0, y: 24 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true, amount: 0.3 }}
          transition={{ duration: 0.6, delay: i * 0.06, ease: [0.16, 1, 0.3, 1] }}
        >
          {item}
        </motion.li>
      ))}
    </ul>
  );
}
```

**GSAP Sticky-Stack (pin at top):** Use `start: "top top"`, `pin: true`, `pinSpacing: false`, and drive previous card's `scale: 0.92, opacity: 0.55` via `trigger: cardEls[i + 1]` (`start: "top bottom"`, `end: "top top"`, `scrub: true`), guarded by `useReducedMotion()` and cleaned up with `ctx.revert()`.

**GSAP Horizontal-Pan:** Wrap in `<section ref={wrap} className="relative overflow-hidden">`, pin `wrap.current` at `start: "top top"`, `end: () => "+=" + distance`, `pin: true`, `scrub: 1`, `invalidateOnRefresh: true`.

---

## 3. Reduced Motion & Accessibility
- Any motion with `MOTION_INTENSITY > 3` **MUST** honor `prefers-reduced-motion` (`useReducedMotion()` in Motion, or `@media (prefers-reduced-motion: reduce)` in CSS).
- Infinite loops, parallax, scroll-hijack, and magnetic physics collapse to static/instant under reduced motion.
- Interactive states: always implement skeletal loading states (no generic spinners), composed empty states, inline form error states, and tactile `:active` feedback (`scale-[0.98]`).
- Forms: label above input, optional helper text, error below input, `gap-2` block spacing, never placeholder-as-label.

---

## 4. Dark Mode Protocol
Dual-mode by default for consumer-facing pages (unless print-emulating editorial).
- Pick **one** strategy: Tailwind `dark:` variant OR semantic CSS variables (`--surface`, `--text-primary`, `--accent`).
- Maintain WCAG AA contrast (AAA target for hero copy) and hierarchy parity across both modes.
- Avoid pure `#000000` and pure `#ffffff` surfaces; use off-black (`zinc-950` / near-black) and off-white.
- Test both light and dark modes before shipping.

---

## 5. Core Web Vitals & Z-Index
- **LCP < 2.5s** (`priority` / preload on hero image), **INP < 200ms**, **CLS < 0.1** (reserve image/font dimensions).
- **Z-Index Discipline:** Never spam arbitrary `z-50` or `z-[9999]`. Reserve z-index strictly for systemic layers (sticky nav, modals, overlays, fixed grain).
- **Mobile Collapse:** Explicitly declare `< 768px` single-column fallbacks (`w-full`, `px-4`, `py-8`) for all high-variance layouts.
