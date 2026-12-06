# Redesign Protocol, Pattern Vocabulary & Pre-Flight Checklist

---

## 1. Redesign Protocol

### A. Detect the Mode
- **Greenfield:** No existing site or full overhaul approved.
- **Redesign - Preserve:** Modernize without breaking the brand. Audit first, extract brand tokens, evolve gradually.
- **Redesign - Overhaul:** New visual language on top of existing content and IA.

If ambiguous, ask **once**: *"Should this redesign preserve the existing brand, or are we starting visually from scratch?"*

### B. Audit Before Touching
Document: brand tokens, IA (page tree, nav, conversion paths), content blocks, patterns to preserve, patterns to retire (AI tells, perf traps), current dials, and SEO baseline (slugs, meta titles, structured data, OG cards).

### C. Preservation Rules & Modernisation Levers
- **Never silently change:** URL slugs, primary nav labels, form field names/order, brand logo/wordmark, legal/cookie copy.
- **Apply levers in order (stop when satisfied):**
  1. Typography refresh
  2. Spacing & vertical rhythm
  3. Color recalibration (preserve existing brand colors; apply LILA override if already purple)
  4. Motion layer
  5. Hero & key-section recomposition
  6. Full block replacement (last resort)

---

## 2. Pattern Vocabulary & Layout Discipline
- **Heroes:** Asymmetric Split, Editorial Manifesto, Video/Media Mask, Kinetic-Type, Curtain-Reveal, Scroll-Pinned.
- **Grids & Sections:** Bento Grid (exact cell count = item count; ≥ 2–3 cells with visual variation), Masonry, Sticky-Stack, Horizontal Scroll Hijack.
- **Long Lists (> 5 items):** Replace `<ul>` / `divide-y` spec tables with 2-col card grids, tabs/accordions, horizontal scroll-snap pills, carousels, or grouped clusters.
- **Quotes:** Max 3 lines of body, typographic quotes (`“ ”`) or none, attribution with regular hyphen (`- `) + name + role/company, zero em-dashes.

---

## 3. Final Pre-Flight Check (All Mandatory)

- [ ] **Design Read** one-liner declared and **Three Dials** set explicitly?
- [ ] **Design system** from `design-systems.md` (1 per project) or **Aesthetic mode** from `aesthetic-modes.md` chosen?
- [ ] **Redesign audit** completed (if redesign)?
- [ ] **ZERO em-dashes (`—`) or en-dashes (`–`)** anywhere visible to the user?
- [ ] **Page Theme Lock & Color Consistency Lock:** One theme, max 1 accent color across the whole page?
- [ ] **Shape Consistency Lock:** One corner-radius scale applied consistently?
- [ ] **Contrast & CTAs:** WCAG AA (4.5:1) on all buttons/forms; desktop CTAs fit on 1 line (≤ 3 words); zero duplicate CTA intents?
- [ ] **Typography:** No default `Inter`/`Roboto`/`Open Sans` (unless justified); no `Fraunces`/`Instrument_Serif` defaults; italic descenders (`y g j p q`) have `leading-[1.1]` + `pb-1`?
- [ ] **Palette:** No AI-purple default; no default beige+brass+espresso on premium-consumer briefs?
- [ ] **Hero:** `min-h-[100dvh]` (never `h-screen`), `pt-24` max, ≤ 4 text elements, headline ≤ 2 lines, subtext ≤ 20 words, CTA visible above the fold?
- [ ] **Nav:** Single line at desktop, height ≤ 80px?
- [ ] **Eyebrow count ≤ ceil(sectionCount / 3)** (hero counts as 1); no section-number eyebrows (`00 / INDEX`)?
- [ ] **Layout variety:** No split-header filler, no 3+ consecutive zigzags, no 3 equal cards, no repeated section layout family?
- [ ] **Real images:** Gen-tool / Picsum / explicit `<!-- TODO -->` slots; zero div-based fake screenshots, zero image-overlay pills, zero fake photo credits?
- [ ] **Social proof:** Logo wall below hero with real SVG logos only (no category sub-labels)?
- [ ] **Clean copy:** No AI clichés, no fake-precise stats, no version footers, no locale/weather strips, no scroll cues, no decorative dots?
- [ ] **Motion & Perf:** `transform`/`opacity` only, no `window.addEventListener("scroll")`, `useReducedMotion()` honored (`MOTION_INTENSITY > 3`), `backdrop-blur` only on fixed/sticky elements, mobile `< 768px` collapse declared?
- [ ] **Dark mode:** Tokens defined and verified in both light and dark modes?
