---
name: product-design-system
description: Apply the Product design system (product-61f9a8) — a subscription-tracker palette, Inter type scale, and tight component kit. Use when building dashboards, subscription/account UIs, or any calm product surface that needs the Product visual language.
user-invocable: true
---

# Product Design System

## What is inside

A reusable package with the canonical `DESIGN.md`, machine-readable `brand.json`, a single combined `colors_and_type.css` token file, light + dark kits, six focused preview cards, an applied UI-kit example, and the original Abo-Tracker-Design source bundle.

Tokens cover:

- Seven color roles (background, surface, foreground, muted, border, accent, accent-secondary) with OKLCH aliases.
- A 13-row display/body/mono type scale with weights, line-heights, and letter-spacing.
- A 12-step spacing scale on an 8px baseline grid.
- A 4-step radius scale, three shadow elevations, and a six-step z-index scale.
- Light + dark themes, plus a compact-density variant.

## Source context

- **Brand extraction id:** `product-61f9a8`
- **Persisted design-system id:** `user:product`
- **Source URL:** `designmd://product`
- **Original assets:** `assets/Abo-Tracker-Design.zip` — index.html (launcher), mobile-ios.html, mobile-android.html, DESIGN-MANIFEST.json, DESIGN-HANDOFF.md.

The Abo-Tracker-Design source is a subscription tracker prototype (German primary, English secondary) for keeping every membership, plan, and renewal in one place. The brand name registered in DESIGN.md is "Product"; the source prototype title is "Abo — Subscription Tracker".

## When to use this skill

- Building subscription, billing, account, or dashboard UIs.
- Building any calm product surface that needs a neutral background, a single high-signal blue accent, Inter type, and 8px grid rhythm.
- Need a tokenized, dark-mode-parity-ready component kit without inventing values.

Skip when:

- The brief needs a louder visual posture (bold, maximalist, retro-futurist, etc.).
- The user provides a different brand spec — defer to that.

## How to use

1. Read `DESIGN.md` for the canonical rules.
2. Load `colors_and_type.css` into your artifact. Use only the documented tokens.
3. Open `system/kit.html` for the light component showcase and `system/kit.dark.html` for dark parity.
4. Open `ui_kits/app/index.html` to see the components composed in a dashboard.
5. For density variants, load `system/tokens.compact.json` or add a `.compact` class.
6. Re-verify with the six `preview/*.html` cards before shipping.

## Design system highlights

- **Single accent discipline.** One blue (`#1677ff`) used at most twice per screen; the rest of the palette is neutral.
- **Inter everywhere.** Display and body share Inter; mono is SFMono-Regular. The voice stays consistent because the typography does.
- **8px grid enforced.** All spacing, padding, and component heights derive from `--space-*` tokens.
- **Dark mode parity.** Every light token has a dark counterpart. Light + dark kits show the same component set.
- **Accessibility baked in.** Captions, body, and headings meet WCAG AA contrast on background and surface. Reduced-motion falls back to opacity-only transitions.

## Token reference (summary)

| Token | Value |
| --- | --- |
| `--color-background` | `#ffffff` |
| `--color-foreground` | `#111111` |
| `--color-accent` | `#1677ff` |
| `--color-accent-secondary` | `#1677ff` (soft tint for hover/focus backgrounds) |
| `--color-surface` | `#f7f8fa` |
| `--color-muted` | `#6b7280` |
| `--color-border` | `#d9dee7` |
| `--radius-md` | `8px` |
| `--space-2` | `8px` (baseline) |

Full tokens: `colors_and_type.css`, `system/variables.css`, `system/variables.dark.css`.

## Files in this package

- `README.md` — package contents, preview manifest, reuse workflow, re-theme notes.
- `DESIGN.md` — palette, type, voice, layout, components, motion, anti-patterns.
- `brand.json` — machine-readable definition.
- `colors_and_type.css` — single-file reusable tokens.
- `SKILL.md` — this file.
- `system/variables.css`, `system/variables.dark.css`, `system/theme.json`, `system/tokens.*.json`, `system/seed.json` — auto-generated token set.
- `system/kit.html`, `system/kit.dark.html` — component showcases.
- `system/artifacts/landing.html`, `deck.html`, `poster.html`, `email.html`, `newsletter.html`, `form.html` — generated deliverable previews.
- `preview/*.html` — six focused reviewable cards.
- `ui_kits/app/index.html` — applied interface example.
- `assets/extracted/` — original source bundle.
