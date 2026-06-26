# Product — Design System

*A subscription tracker for keeping every membership, plan and renewal in one place.*

Product is a reusable, token-driven design system for subscription and account-management surfaces. It pairs a calm neutral palette with a single high-signal blue accent, a 13-row type scale anchored on Inter, and a tight component kit (Button, Card, Form, Navigation plus IconButton, Badge, Input, ListItem, Modal, Tabs, Alert, Avatar, Tooltip, Divider).

## Source

- **Source:** `designmd://product`
- **Brand extraction id:** `product-61f9a8`
- **Persisted design-system id:** `user:product`
- **Imported from:** `brand-extraction`
- **Original assets:** `assets/Abo-Tracker-Design.zip` (entry `index.html`, iOS prototype, Android prototype, machine-readable manifest, implementation handoff)

### Preserved source assets

Every file from the original bundle is preserved byte-for-byte under `assets/extracted/`:

| File | Purpose |
| --- | --- |
| `assets/extracted/index.html` | Launcher/overview with inlined `:root` design tokens |
| `assets/extracted/mobile-ios.html` | iOS prototype (Dynamic Island, Tab-Bar, Bottom-Sheet) |
| `assets/extracted/mobile-android.html` | Android Material 3 prototype (Bottom-Nav with pill indicator) |
| `assets/extracted/DESIGN-MANIFEST.json` | Machine-readable manifest: screens, tokens, viewports, interactions |
| `assets/extracted/DESIGN-HANDOFF.md` | Implementation handoff notes |

> No fonts, images, or icons were shipped in the source bundle — all styling is inlined in the HTML `<style>` blocks. `colors_and_type.css` binds Inter via Google Fonts and ships a complete fallback stack.

## Product Context

Abo — Subscription Tracker keeps every membership, plan, and renewal in one place. Built for customers who run 5+ subscriptions and need a single calm dashboard.

**Voice:** confident, neutral, utilitarian, modern-minimal, restrained, trustworthy. Speaks like a well-built tool, not a marketing brochure.

**Pillars**

- **Precision** — every figure, date, and amount is exact; never round, never vague.
- **Restraint** — the surface recedes so the work shows up; decoration is the exception.
- **Accessibility** — readable at a glance for everyone; type, contrast, and motion earn their keep.
- **Momentum** — steady, predictable progress on what matters; no urgency theatre.

**Vocabulary.** Use: customer, member, plan, billing, account, subscription, dashboard, summary, status, receipt, renewal. Avoid: revolutionary, game-changing, unleash, supercharge, world-class, unlock, disrupt.

## Package Contents

| Path | What it is |
| --- | --- |
| `DESIGN.md` | Canonical design rules (palette, type, voice, layout, components, motion, anti-patterns) |
| `brand.json` | Machine-readable system definition |
| `colors_and_type.css` | Reusable color, type, spacing, radius, and shadow tokens |
| `SKILL.md` | Agent-facing usage skill |
| `system/variables.css` | Light-theme CSS custom properties (`--brand-*`) |
| `system/variables.dark.css` | Dark-theme CSS custom properties |
| `system/theme.json` | antd `ConfigProvider` theme |
| `system/tokens.default.json` | Full derived DesignTokens (light) |
| `system/tokens.dark.json` | Full derived DesignTokens (dark) |
| `system/tokens.compact.json` | Compact-density derived DesignTokens |
| `system/seed.json` | Source seed (single source of truth for token generation) |
| `system/kit.html` | Component showcase (light) |
| `system/kit.dark.html` | Component showcase (dark) |
| `system/index.html` | Gallery linking previews and live component samples |
| `system/artifacts/landing.html` | Full landing page (hero → features → pricing → FAQ → CTA) |
| `system/artifacts/deck.html` | 9-slide pitch deck |
| `system/artifacts/poster.html` | 3:4 print-style poster |
| `system/artifacts/email.html` | Marketing email |
| `system/artifacts/newsletter.html` | Multi-story digest email |
| `system/artifacts/form.html` | Split-screen contact / signup |
| `preview/colors-primary.html` | Color swatches with hex + OKLCH + role |
| `preview/typography-specimens.html` | Display/body/mono specimens |
| `preview/spacing-tokens.html` | 8px grid + space-1..12 |
| `preview/components-buttons.html` | Button variants + states |
| `preview/radius-shadows.html` | Radius + shadow tokens |
| `preview/brand-assets.html` | Typography + voice + logo placeholder notes |
| `ui_kits/app/index.html` | Applied interface example (sidebar + dashboard + detail) |
| `ui_kits/app/README.md` | UI kit usage notes |
| `assets/extracted/` | Original Abo-Tracker-Design prototype files |

## Preview Manifest

Six focused reviewable HTML cards live under `preview/`:

- `preview/colors-primary.html` — every registered color role as a swatch with hex, OKLCH, and usage.
- `preview/typography-specimens.html` — full 13-row type scale across display, body, and mono.
- `preview/spacing-tokens.html` — 8px grid visualization + `--space-1..12` reference.
- `preview/components-buttons.html` — button variants, sizes, and states.
- `preview/radius-shadows.html` — radius scale and shadow elevations.
- `preview/brand-assets.html` — typography sample, voice adjectives, logo placeholder notes.

Open `system/index.html` for a gallery that links every preview and artifact.

## How to Reuse

1. **Tokens.** Drop `colors_and_type.css` into your project. Use only the documented `--color-*`, `--text-*`, `--space-*`, `--radius-*`, `--shadow-*`, and `--z-*` tokens.
2. **Type.** Inter is the display + body face. If unavailable, fall back through `system-ui, -apple-system, 'Segoe UI', 'Helvetica Neue', Arial, sans-serif`. Use SFMono-Regular (and platform mono fallbacks) for code.
3. **Components.** Open `system/kit.html` (light) and `system/kit.dark.html` (dark) for live component patterns. `ui_kits/app/index.html` shows them composed in a working dashboard.
4. **Density.** Default control height is 32px. Add the `.compact` class (or load `tokens.compact.json`) to drop to 28px.
5. **Dark mode.** Load `variables.dark.css` or add the `.dark` class to your root element.

## Review workflow

Before shipping a new artifact built on this system, run this checklist:

1. **Open the preview cards.** Walk through `preview/colors-primary.html`, `preview/typography-specimens.html`, `preview/spacing-tokens.html`, `preview/components-buttons.html`, `preview/radius-shadows.html`, `preview/brand-assets.html`. Confirm every value used in your artifact matches a documented token.
2. **Open the kit.** Compare your component code to `system/kit.html` (light) and `system/kit.dark.html` (dark). If a component diverges from the kit, update the kit first, then propagate.
3. **Open the applied UI kit.** `ui_kits/app/index.html` shows the components composed in a dashboard — use it as a reference for spacing, hierarchy, and accent discipline.
4. **Run the audit.** From the project root: `od tools connectors design-system-package-audit --path . --fail-on-warnings`. Address any errors before merging.
5. **Cross-check DESIGN.md.** Confirm voice adjectives, vocabulary, and anti-patterns from `DESIGN.md` are honored in copy and imagery.

## Re-Theme

The whole system traces back to `system/seed.json`. Change `colorPrimary` and re-run the engine — every token, component, and artifact follows.

## Provenance

Design system extracted from a pasted DESIGN.md plus the `Abo-Tracker-Design.zip` source bundle. The source prototype title is "Abo — Subscription Tracker"; the brand name registered in DESIGN.md is "Product". Preserve provenance when forking.

## Provenance

Formalized by Open Design from candidate 364dc04d-25a5-458e-973f-f6a28c8bfe0b.
