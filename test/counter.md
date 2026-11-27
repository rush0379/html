# modern-css-rules.md

**Primary Directive:** Write CSS using modern native platform features (Baseline Widely Available) instead of preprocessor syntax, obsolete hacks, or JavaScript fallbacks.

**Negative Constraints — DO NOT:**

- Use `float` or `clearfix` for layout — use Grid/Flexbox with `gap`.
- Use `normalize.css` — use a minimal reset with `box-sizing: border-box` and `max-width: 100%` on media.
- Use `padding-top: 56.25%` aspect-ratio hacks — use `aspect-ratio`.
- Use `100vh` for full-height sections — use `dvh` or `svh` to prevent mobile clipping.
- Use viewport media queries for reusable components — use `@container` queries.
- Use `!important` or specificity wars — use `@layer` to control cascade order.

**High-Leverage Rules:**

- **Layout:** Use CSS Grid (with `subgrid` for nested track alignment) and Flexbox `gap` for spacing; prefer intrinsic sizing (`min-content`, `fit-content`) over fixed pixels.
- **Selectors & Cascade:** Use `:has()` for parent/relational styling; native CSS nesting (no Sass); `@layer` to order third-party vs. app styles.
- **Sizing & Units:** Use `clamp(min, preferred, max)` for fluid type/spacing; logical properties (`margin-inline`, `padding-block`) instead of physical left/right.
- **Color:** Prefer `oklch()` for perceptually uniform palettes; use `color-mix()` for programmatic tints.
- **Motion:** Use the View Transitions API; always gate animations behind `prefers-reduced-motion: reduce`.

**Guardrails:**

- Provide `@supports` fallbacks only for features not yet Baseline Widely Available; check caniuse before shipping.
- Reserve space with `aspect-ratio` to prevent CLS; animate `transform`/`opacity`, never `width`/`height`.
- Use `width: min(100% - 2rem, 1200px)` with `margin-inline: auto` for readable containers.
- Include the viewport meta tag; never disable pinch-zoom (`user-scalable=no`).
- Output only valid CSS; no hacks, no vendor-prefix-only properties, no JS-dependent styling for layout.
