---
name: "ARTÉ — Luxury Art & Creative Studio"
description: "Dark luxury contemporary art gallery and creative academy design system supporting RTL Persian and LTR English experiences."
---

## Overview

ARTÉ (آرتِه) is a contemporary art center and creative academy offering visual arts, sculpture and ceramics, digital art, and art history programs. The visual direction pairs the quiet authority of a contemporary art museum with the warmth of an atelier: deep charcoal and obsidian surfaces, museum-lit photography, restrained burgundy accents for primary actions, warm ivory typography, and muted gold hairline borders.

The design avoids bright colors, neon effects, excessive gradients, backdrop blurs (`backdrop-blur`), and generic SaaS patterns. Persian (`dir="rtl"`) is the primary editorial language; English (`dir="ltr"`) mirrors the exact layout, spacing, and token hierarchy.

## Colors

The palette is strictly dark-luxury. Black and charcoal tones form the architectural canvas, burgundy (`#861D2D`) anchors primary actions and the brand mark, warm ivory (`#F0E6D8`) carries primary reading copy, and muted gold (`#C5A16B` and `#8C704E`) defines borders, dividers, and subtle highlights.

```yaml
colors:
  primary: "#861D2D"
  on-primary: "#F0E6D8"
  primary-container: "#5D101F"
  on-primary-container: "#F0E6D8"
  secondary: "#C5A16B"
  on-secondary: "#111111"
  surface: "#111111"
  on-surface: "#F0E6D8"
  surface-container-low: "#191615"
  surface-container: "#1D1A18"
  surface-container-high: "#25211E"
  on-surface-variant: "#B5AAA0"
  outline: "#8C704E"
  outline-variant: "#3D3228"
  error: "#D9534F"
  on-error: "#111111"
```

## Typography

Persian typography (`Vazirmatn`) is the primary typographic voice across all RTL screens, providing crisp geometric legibility and balanced vertical rhythm. For English LTR screens and brand marks, `Cormorant Garamond` delivers editorial gallery gravitas for headings while `Inter` handles body and interface labels.

```yaml
typography:
  display-lg:
    fontFamily: "Vazirmatn"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 64px
  display-lg-mobile:
    fontFamily: "Vazirmatn"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 42px
  headline-lg:
    fontFamily: "Vazirmatn"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 46px
  headline-lg-mobile:
    fontFamily: "Vazirmatn"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 34px
  headline-md:
    fontFamily: "Vazirmatn"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 34px
  title-lg:
    fontFamily: "Vazirmatn"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 30px
  title-md:
    fontFamily: "Vazirmatn"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 26px
  body-lg:
    fontFamily: "Vazirmatn"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 30px
  body-md:
    fontFamily: "Vazirmatn"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 26px
  label-lg:
    fontFamily: "Vazirmatn"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
  label-sm:
    fontFamily: "Vazirmatn"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 18px
  brand-serif:
    fontFamily: "Cormorant Garamond"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: 2px
  en-body:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
```

## Layout & Spacing

Desktop layouts use a 12-column centered container (`max-w-7xl`, 1280px) with generous horizontal breathing room and vertical section rhythm. Mobile layouts stack to a single column with 16px–20px page margins. Sibling elements are spaced via `gap-*` on Grid and Flex containers rather than outer margins.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 32px
```

## Elevation & Depth

Depth is conveyed strictly through tonal surface stepping (`#111111` primary canvas -> `#191615` alternating bands -> `#1D1A18` cards) combined with crisp `1px` muted gold (`#8C704E`) or subtle bronze (`#3D3228`) hairline borders. Heavy drop shadows and glassmorphic blurs are never used.

## Shapes

Corners are restrained and architectural. Cards and media frames use `12px` (`md`), inputs and smaller containers use `8px` (`DEFAULT`), and primary pill buttons use `9999px` (`full`) to echo the established ARTÉ brand identity.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are subtle, tactile, and unhurried—never bouncy or theatrical. Hover states shift border tones toward muted gold (`#C5A16B`), deepen burgundy fills (`#5D101F`), or gently translate directional arrows.

```yaml
motion:
  state-change:
    duration: 200ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 300ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

Copy is poised, poetic yet clear, and grounded in contemporary fine art education. Persian text uses natural, literary phrasing without machine-translated stiffness. Action labels use clear verbs («رزرو نوبت», «بیشتر بدانید», «ادامه مطلب», «ورود / ثبت نام»).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Accordion** → `@components/accordion.html` — `accordion-single`, `accordion-group`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`

## Do's and Don'ts

- **Do** use `dir="rtl"` on `<html>` for all Persian pages and `dir="ltr"` for all English pages.
- **Do** preserve the ARTÉ brand mark (`ARTÉ` uppercase serif, warm ivory on burgundy or dark header, with «مرکز هنر و خلاقیت» / `ART & CREATIVE STUDIO` and `EST. 2026`).
- **Do** use thin muted-gold (`#8C704E` / `#C5A16B`) borders and dividers.
- **Don't** use `backdrop-blur`, glassmorphism, neon glows, or bright purple/blue gradients.
- **Don't** use pure `#000000` backgrounds; use `#111111`, `#191615`, and `#1D1A18`.
- **Don't** overcrowd cards with extra badges or multi-line clutter.
