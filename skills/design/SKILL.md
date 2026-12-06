---
name: design
description: Anti-slop frontend design skill for landing pages, portfolios, agency/luxury experiences, utilitarian minimalist UIs, and redesigns. Infers the brief, selects an aesthetic mode or real design system, enforces strict typography/color/layout/a11y guardrails, and routes to specialized references.
---

# Design Skill (Frontend UI & Aesthetic Architecture)

> Landing pages, portfolios, editorial/minimalist interfaces, and redesigns.
> Every rule below is **contextual**. First read the brief, then load only the reference files that fit.
> **Out of scope:** Dense dashboards/admin panels, data tables, multi-step wizards, code editors, native mobile, realtime collab UIs. For those, point to the right design system in [design-systems.md](./references/design-systems.md).

---

## 0. Brief Inference (Read the Room First)

Before touching code, read these signals:
1. **Page kind:** landing (SaaS / consumer / agency / event), portfolio, editorial/blog, or redesign (preserve vs. overhaul).
2. **Vibe words:** "minimalist / Linear-style / document" vs. "Awwwards / Apple-y / luxury / haptic" vs. "trust-first / public-sector / B2B".
3. **Audience & existing brand assets:** B2B procurement vs. design-conscious consumer vs. recruiter; existing logo, colors, typography.
4. **Quiet constraints:** accessibility-first, public-sector, regulated industries (these override aesthetic preference).

Output a one-line **Design Read** before generating:
> *"Reading this as: `<page kind>` for `<audience>`, with a `<vibe>` language, leaning toward `<design system or aesthetic mode>`."*

If the brief genuinely diverges, ask **one** clarifying question; otherwise proceed.

---

## 1. The Three Dials

Set these explicitly from the Design Read (baseline `8 / 6 / 4` unless overridden):
- **`DESIGN_VARIANCE`** (1 = symmetric, 10 = asymmetric/editorial)
- **`MOTION_INTENSITY`** (1 = static, 10 = physics/scroll-choreographed)
- **`VISUAL_DENSITY`** (1 = art gallery/airy, 10 = cockpit/compact)

| Signal | VARIANCE | MOTION | DENSITY |
|---|---:|---:|---:|
| Minimalist / clean / editorial / Linear-style | 5–6 | 3–4 | 2–3 |
| Premium consumer / Apple-y / luxury / brand | 7–8 | 5–7 | 3–4 |
| Playful / Awwwards / experimental / agency | 9–10 | 8–10 | 3–4 |
| Default landing page / portfolio | 7–9 | 6–8 | 3–5 |
| Trust-first / public-sector / regulated | 3–4 | 2–3 | 4–5 |
| Redesign (preserve / overhaul) | match / +2 | +1 / +2 | match |

---

## 2. Route to Foundation or Aesthetic Mode

1. **Real Design System?** (Fluent, Material 3, Carbon, Polaris, Atlaskit, Primer, GOV.UK, USWDS, Bootstrap, Radix Themes, shadcn/ui) → Read [design-systems.md](./references/design-systems.md) for install commands, canonical docs, and the one-system-per-project rule.
2. **Bespoke Aesthetic?** → Read [aesthetic-modes.md](./references/aesthetic-modes.md) and pick ONE mode:
   - **Utilitarian Minimalism** (warm monochrome `#FFFFFF`/`#F7F6F3`, `1px solid #EAEAEA` flat bento, muted pastel tags, no gradients/heavy shadows).
   - **High-Craft Agency / Haptic** (Variance Engine: Ethereal Glass / Editorial Luxury / Soft Structuralism; Double-Bezel nested cards, Button-in-Button CTAs, Fluid Island nav).
   - **Tailwind v4 Custom** (default modern SaaS/marketing).
3. **Motion / Dark Mode / Perf?** → Read [motion-and-perf.md](./references/motion-and-perf.md) whenever `MOTION_INTENSITY > 3` or building dark mode.
4. **Redesign or Full Pre-Flight Audit?** → Read [redesign-and-blocks.md](./references/redesign-and-blocks.md).

---

## 3. Non-Negotiable Core Guardrails

### Typography & Copy
- **No default `Inter`, `Roboto`, `Open Sans`, `Arial`, `Helvetica`.** Reach for `Geist`, `Satoshi`, `Cabinet Grotesk`, `Plus Jakarta Sans`, or `SF Pro Display` (override only for explicit Linear-neutral or public-sector briefs).
- **Serif discipline:** Never default to serif for "creative" briefs; `Fraunces` and `Instrument_Serif` are banned as defaults. Only use serif when genuinely editorial/luxury/publication and rotate from [aesthetic-modes.md](./references/aesthetic-modes.md).
- **Same-family emphasis:** Emphasize words inside headlines with bold/italic of the same font, never a random serif-in-sans mix. Add `leading-[1.1]` + `pb-1` when italicizing descenders (`y g j p q`).
- **Zero em-dashes (`—`) or en-dashes (`–`)** anywhere visible to the user (headlines, body, quotes, pills, captions, buttons). Use periods, commas, colons, or regular hyphens `-`.
- **Copy self-audit:** No AI clichés ("Elevate", "Seamless", "Unleash", "Next-Gen", "Game-changer", "Delve"), no "Jane Doe" / "Acme" placeholders, no fake-precise stats, no emojis by default.

### Color, Shape & Contrast
- **Page Theme Lock & Color Consistency Lock:** One theme (light, dark, or `prefers-color-scheme`) and max 1 accent color across the entire page. No pure `#000000` or `#ffffff` surfaces where depth is needed.
- **No AI-purple/neon glow** by default; **no default warm-beige + brass/oxblood + espresso** on premium-consumer briefs (rotate palettes).
- **Shape Consistency Lock:** One corner-radius scale across the whole page.
- **WCAG AA Contrast & Single-Line CTAs:** Every button and form input must pass 4.5:1 contrast. Primary CTAs fit on 1 line at desktop (≤ 3 words) with zero duplicate CTA intents on the same page.

### Layout, Hero & Visuals
- **Hero fits initial viewport (`min-h-[100dvh]`, never `h-screen`):** Max `pt-24` top padding, max 4 text elements (optional single eyebrow OR brand strip, ≤ 2-line headline, ≤ 20-word subtext, CTAs). Trust logo walls go *below* the hero (SVG logos only, no category sub-labels).
- **Navigation:** Single line on desktop, height ≤ 80px.
- **Anti-repetition & Restraint:** Max 1 eyebrow per 3 sections; no section-number eyebrows (`00 / INDEX`); no split-header ("big left headline + small right filler paragraph"); max 2 consecutive zigzag sections; no 3 equal cards; bento cell count must match item count with visual diversity across cells.
- **Real images required:** Use image-gen tools first, `https://picsum.photos/seed/{context}/{w}/{h}` second, or explicit `<!-- TODO -->` slots. **Never** build div-based fake screenshots, hand-rolled decorative SVG illustrations, or overlay pills/fake photo credits on images.
- **Icons:** Use `@phosphor-icons/react`, `hugeicons-react`, `@radix-ui/react-icons`, or `@tabler/icons-react` (1 family per project, consistent `strokeWidth`). Avoid `lucide-react` unless requested.

### Final Check
Before finishing, run the full checklist in [redesign-and-blocks.md](./references/redesign-and-blocks.md).
