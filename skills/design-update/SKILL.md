---
name: design-update
description: Update, polish, or build web UI with a strict technical floor and anti-AI-slop rules. Use when refreshing an existing screen, redesigning a page, styling new components, or fixing generic AI-looking interfaces.
---

# Design Update

Improve visual craft and front-end quality without introducing generic AI aesthetics or breaking the project's existing system.

## Respect the existing system first

- Read existing design tokens, Tailwind/CSS config, typography, and component primitives before writing styles.
- Keep the project's established visual language, density, and component library. Fix inconsistencies rather than inventing a parallel style.
- Use `minimalistic-design-audit` when visual hierarchy or competing CTAs are the main problem, and `ux-audit` when the task involves broken flows or missing states.

## Technical floor (non-negotiable)

- **Tokens only:** Route colors, spacing scale, radii, and font families through declared tokens (`:root` variables or framework theme), never ad-hoc literals scattered in components.
- **Safe motion:** Never use `transition: all`. Animate compositor-friendly properties (`transform`, `opacity`), not layout properties (`width`, `height`, `top`, `left`). Provide `prefers-reduced-motion: reduce` fallbacks.
- **Overflow and layout resilience:** Avoid `100vw` horizontal overflow traps; prefer `overflow-x: clip` where clipping is needed. Give grid tracks with media `minmax(0, 1fr)` and long headings `min-width: 0; overflow-wrap: break-word`. Cap content width cleanly on wide viewports.
- **Accessibility and semantics:** Use semantic HTML5 (`header`, `main`, `nav`, `section`, `article`, `button`). Ensure visible `:focus-visible` states on every interactive element and legible contrast across light/dark surfaces.
- **No fabricated content:** Never invent metrics, testimonials, customer logos, case-study counts, or fake success states for forms that do nothing.

## Anti-AI-slop blacklist

Avoid these defaults unless the brand explicitly calls for them:

- Purple-to-blue gradients, neon glow shadows, glassmorphism over noisy backgrounds, and nested cards inside cards.
- Emoji used as UI icons or decorative status dots next to headings/labels.
- Overused uppercase tracked-caps eyebrow labels above every heading, middle-dot-joined meta strings (`Fast · Secure · AI`), arrows glued into link text, or one italic/colored accent word inside every headline.
- Crowded heroes: the primary headline, concise supporting copy, and main action should fit the initial desktop viewport without scrolling, with one clear primary CTA per decision area.

## Verify after editing

1. Run the project's typecheck, linter, and build commands and fix any regressions.
2. When browser inspection is requested or available for the task, check rendered desktop and mobile widths for overflow, hierarchy, contrast, and keyboard focus.
3. Summarize the visual and structural changes concisely and note anything not verified in a browser.
