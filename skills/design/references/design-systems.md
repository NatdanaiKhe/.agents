# Design Systems & Platform Approximations

If the brief aligns with a real design system, install and use the **official** package. **One system per project** — never mix Material + shadcn or Fluent + Carbon.

---

## 1. Brief → Design System Map

| Brief reads as... | Reach for | Why |
|---|---|---|
| Microsoft / enterprise SaaS / dashboards | `@fluentui/react-components` or `@fluentui/web-components` | Official Fluent UI tokens + a11y |
| Google-ish UI / Material-flavored product | `@material/web` + Material 3 tokens | Official Material Theming |
| IBM-style B2B / enterprise analytics | `@carbon/react` + `@carbon/styles` | Mature data-density patterns |
| Shopify app surfaces | `polaris.js` web components / Polaris React | Required for Shopify admin UI |
| Atlassian / Jira-style product | `@atlaskit/*` + `@atlaskit/tokens` | Official Atlassian DS |
| GitHub-style devtool / community page | `@primer/css` or `@primer/react-brand` | Official Primer (`Brand` for marketing) |
| UK public-sector service | `govuk-frontend` | Legally / regulatorily expected |
| US public-sector / trust-first | `uswds` | Official US Web Design System |
| Fast local-business / agency MVP | `bootstrap` (5.3) | Boring, fast, reliable |
| Modern accessible React foundation | `@radix-ui/themes` | Primitives + polished theme |
| Modern SaaS where you own the code | `shadcn/ui` (never ship default state) | Customizable owned components |
| Tailwind-based SaaS / AI marketing | Tailwind v4 utilities + `dark:` | Default for indie/small teams |

---

## 2. Install Commands

```bash
# Material Web (Material 3)
npm install @material/web

# Fluent UI React (v9) / Web Components
npm install @fluentui/react-components
npm install @fluentui/web-components @fluentui/tokens

# IBM Carbon
npm install @carbon/react @carbon/styles

# Radix Themes
npm install @radix-ui/themes

# shadcn/ui
npx shadcn@latest init
npx shadcn@latest add button card badge separator input

# Primer CSS / Brand
npm install --save @primer/css
npm install @primer/react-brand

# GOV.UK / USWDS
npm install govuk-frontend
npm install uswds

# Atlassian (Atlaskit)
yarn add @atlaskit/css-reset @atlaskit/tokens @atlaskit/button @atlaskit/badge @atlaskit/section-message @atlaskit/card

# Bootstrap 5.3
npm install bootstrap

# Shopify Polaris Web Components (HTML <head>)
# <meta name="shopify-api-key" content="%SHOPIFY_API_KEY%" />
# <script src="https://cdn.shopify.com/shopifycloud/polaris.js"></script>
```

---

## 3. Aesthetic-Only Implementations (No Official Package)

| Aesthetic | Honest Implementation |
|---|---|
| Glassmorphism | `backdrop-filter`, layered borders, highlight overlays, `prefers-reduced-transparency` solid fallback |
| Bento Grids | CSS Grid with mixed cell spans |
| Brutalism | Native CSS, monospace, raw borders |
| Editorial / Magazine | Serif/editorial type, asymmetric grid, generous whitespace |
| Dark Tech / Hacker | Mono + single accent, terminal motifs |
| Aurora / Mesh Gradients | SVG or layered radial gradients |
| Kinetic Typography | Native CSS animations, scroll-driven animations, or isolated GSAP |
| **Apple Liquid Glass** | Apple-platform-only HIG material; **no official web CSS package exists**. Label web versions clearly as glassmorphism approximations. |

### Apple Liquid Glass Web Approximation Skeleton

```css
/* Web glassmorphism approximation (not official Apple Liquid Glass) */
.liquid-glass-web-approx {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  border-radius: 999px;
  border: 1px solid rgb(255 255 255 / .32);
  background:
    linear-gradient(135deg, rgb(255 255 255 / .30), rgb(255 255 255 / .08)),
    rgb(255 255 255 / .12);
  backdrop-filter: blur(24px) saturate(180%) contrast(1.05);
  -webkit-backdrop-filter: blur(24px) saturate(180%) contrast(1.05);
  box-shadow:
    inset 0 1px 0 rgb(255 255 255 / .48),
    inset 0 -1px 0 rgb(255 255 255 / .12),
    0 18px 60px rgb(0 0 0 / .18);
}

@media (prefers-color-scheme: dark) {
  .liquid-glass-web-approx {
    border-color: rgb(255 255 255 / .18);
    background:
      linear-gradient(135deg, rgb(255 255 255 / .16), rgb(255 255 255 / .04)),
      rgb(15 23 42 / .42);
    box-shadow:
      inset 0 1px 0 rgb(255 255 255 / .22),
      0 18px 60px rgb(0 0 0 / .42);
  }
}

@media (prefers-reduced-transparency: reduce) {
  .liquid-glass-web-approx {
    background: rgb(255 255 255 / .96);
    backdrop-filter: none;
    -webkit-backdrop-filter: none;
  }
}
```
