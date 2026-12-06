# Aesthetic Modes & Palette Reference

Pick **one** mode based on the Design Read, or use Tailwind v4 custom utilities with rotated palettes.

---

## Mode A: Utilitarian Minimalism (Editorial / Document-Style)

Best for workspace platforms, calm SaaS, documentation-inspired marketing, and editorial tools.

### Constraints
- **No gradients, neon colors, or 3D glassmorphism** (beyond subtle navbar blurs).
- **No heavy drop shadows** (`shadow-md/lg/xl` banned). Ultra-diffuse shadows `< 0.05` opacity only.
- **No `rounded-full` on large containers, cards, or primary buttons.** Keep radii crisp (`8px–12px` for cards, `4px–6px` for buttons).
- **No large primary-colored hero backgrounds.**

### Typography & Warm Monochrome Palette
- **Sans:** `'SF Pro Display', 'Geist Sans', 'Helvetica Neue', 'Switzer', sans-serif`
- **Serif (editorial quotes/hero only):** `'Lyon Text', 'Newsreader', 'Playfair Display', serif` (`letter-spacing: -0.02em` to `-0.04em`, `line-height: 1.1`)
- **Mono:** `'Geist Mono', 'SF Mono', 'JetBrains Mono', monospace`
- **Body text:** Off-black `#111111` or `#2F3437`, `line-height: 1.6`. Muted secondary text: `#787774`.
- **Canvas / Surface / Borders:** `#FFFFFF`, `#F7F6F3`, `#FBFBFA`; cards `#FFFFFF` or `#F9F9F8` with `border: 1px solid #EAEAEA` (or `rgba(0,0,0,0.06)`).
- **Muted Spot Pastels (tags, inline code, subtle icon badges only):**
  - Pale Red: `#FDEBEC` (Text: `#9F2F2D`)
  - Pale Blue: `#E1F3FE` (Text: `#1F6C9F`)
  - Pale Green: `#EDF3EC` (Text: `#346538`)
  - Pale Yellow: `#FBF3DB` (Text: `#956400`)

### Components & Motion
- **Primary CTA:** Solid `#111111`, text `#FFFFFF`, `rounded-[4px]`–`rounded-[6px]`, no shadow, hover `#333333` + `active:scale-[0.98]`.
- **Accordions:** No container boxes; separate with `border-bottom: 1px solid #EAEAEA` and sharp `+`/`-` toggles.
- **Keystrokes (`<kbd>`):** `border: 1px solid #EAEAEA`, `rounded-[4px]`, `bg-[#F7F6F3]`, monospace.
- **Faux-OS Window Chrome:** Minimal white top bar with three small light-gray circles when mocking up software.
- **Icons:** Phosphor (Bold/Fill) or Radix UI Icons.
- **Motion:** `translateY(12px)` + `opacity: 0` over `600ms` with `cubic-bezier(0.16, 1, 0.3, 1)` via `IntersectionObserver`.

---

## Mode B: High-Craft Agency / Haptic Architecture (Awwwards-Tier)

Best for flagship launches, creative studios, luxury/consumer brands, and high-motion portfolios.

### Creative Variance Engine (Pick 1 Vibe + 1 Layout)
**Vibe & Texture Archetypes:**
1. **Ethereal Glass (SaaS / AI / Tech):** Deep OLED black (`#050505`), radial mesh accents, vantablack cards with `backdrop-blur-2xl` and `white/10` hairlines, wide geometric Grotesk type.
2. **Editorial Luxury (Lifestyle / Real Estate / Agency):** Warm tones, high-contrast Variable Serif headings, subtle fixed CSS film-grain overlay (`opacity-[0.03]`).
3. **Soft Structuralism (Consumer / Health / Portfolio):** Silver-grey or pure white canvas, bold Grotesk type, airy floating components with ultra-soft ambient shadows.

**Layout Archetypes (with mandatory `< 768px` collapse):**
1. **Asymmetrical Bento:** Mixed-span CSS Grid (`col-span-8 row-span-2` + stacked `col-span-4`). Collapses to `grid-cols-1 gap-6` on mobile.
2. **Z-Axis Cascade:** Layered card stack with slight depth/rotation (`-2deg`/`3deg`). Remove all rotations and negative overlaps below `768px`.
3. **Editorial Split:** Massive left typography (`w-1/2`) + interactive horizontal pills/staggered cards on right (`w-1/2`). Collapses to `w-full` vertical stack on mobile.

### Haptic Component Patterns
- **Double-Bezel (Doppelrand):** Never place a major card flat on the canvas.
  - *Outer shell:* `bg-black/5` or `bg-white/5`, `ring-1 ring-black/5` or `border border-white/10`, `p-1.5` or `p-2`, `rounded-[2rem]`.
  - *Inner core:* Distinct surface, `shadow-[inset_0_1px_1px_rgba(255,255,255,0.15)]`, concentric radius `rounded-[calc(2rem-0.375rem)]`.
- **Button-in-Button CTA:** Pill button (`rounded-full px-6 py-3`) with trailing arrow nested inside its own circular wrapper (`w-8 h-8 rounded-full bg-black/5 dark:bg-white/10 flex items-center justify-center`). On hover (`group`), button presses (`active:scale-[0.98]`) and inner circle translates diagonally (`group-hover:translate-x-1 group-hover:-translate-y-[1px] scale-105`).
- **Fluid Island Nav:** Floating glass pill (`mt-6 mx-auto w-max rounded-full`), hamburger morphs to `X` (`rotate-45`/`-rotate-45`), full-screen `backdrop-blur-3xl` overlay with staggered link reveal (`translate-y-12 opacity-0` → `0 / 100`).
- **Motion Curve:** Custom cubic-bezier (`duration-700 ease-[cubic-bezier(0.32,0.72,0,1)]`), never `linear` or `ease-in-out`.

---

## Palette & Serif Rotation Pools

### Premium-Consumer Palette Ban & Alternatives
Do **not** default to warm beige/cream (`#f5f1ea`, `#f7f5f1`, `#efeae0`) + brass/ochre/oxblood (`#b08947`, `#b6553a`, `#9a2436`) + espresso (`#1a1714`) unless the brand explicitly specifies it. Rotate across:
- **Cold Luxury:** silver-grey + chrome + smoke
- **Forest:** deep green + bone + amber accent
- **Black & Tan:** true off-black + warm tan, sharp contrast
- **Cobalt + Cream:** saturated blue against a single neutral
- **Terracotta + Slate:** warm rust against cool grey
- **Olive + Brick + Paper:** muted olive + brick-red accent
- **Pure Monochrome + Single Pop:** off-white + off-black + one saturated accent

### Serif Rotation Pool (Only When Justified)
Never use `Fraunces` or `Instrument_Serif` as defaults. Rotate from:
`PP Editorial New`, `GT Sectra Display`, `Cardinal Grotesque`, `Reckless Neue`, `Tiempos Headline`, `Recoleta`, `Cormorant Garamond`, `Playfair Display`, `EB Garamond`, `IvyPresto`, `Migra`, `Editorial Old`, `Saol Display`, `Söhne Breit Kursiv`, `Domaine Display`, `Canela`, `Schnyder`, `Tobias`, `NB Architekt`, `ITC Galliard`.
