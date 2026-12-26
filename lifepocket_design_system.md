---
name: "LifePocket"
description: "Soft, tactile personal life management design system pairing pastel lilac-to-peach ambient gradients with crisp white 24px cards, near-black primary actions, and lime progress accents."
---

## Overview

LifePocket is a calm, premium personal life management app ("Your Entire Life. One Pocket.") built around effortless clarity and generous breathing room. Every screen centers on a single primary action framed by soft, rounded white cards floating over a warm pastel atmospheric wash.

- **Style:** Soft Minimalism with tactile pill controls, extra-diffused ambient shadows, and high-contrast near-black focal elements.
- **Audience:** Everyday organizers managing documents, reminders, tasks, notes, and personal finances in BDT (৳).
- **Theme Polarity:** Light mode only by default, anchored by a signature top gradient wash (`#E7C9EA` lilac to `#F1DDD6` peach, fading into `#F2F1F3` neutral mist).

## Colors

The palette balances serene pastel atmosphere with crisp, unmistakable interactive contrast. Near-black (`#17161A`) grounds primary buttons, active navigation pills, and summary cards, while Lime (`#C9DB7A`) highlights progress rings, active chips, and positive momentum. Priority states use distinct semantic hues paired with explicit text labels (`Low`, `Medium`, `High`).

- **Ink Black (`#17161A`):** Primary buttons, active bottom-bar pill, top-right "+" action, and dark summary cards.
- **Lime Pulse (`#C9DB7A`):** Progress rings, progress bars, and selected filter chips with `#17161A` foreground.
- **Ambient Gradient (`#E7C9EA` → `#F1DDD6` → `#F2F1F3`):** Soft top atmospheric wash transitioning smoothly into the neutral page canvas.
- **Priority Semantics:** Low (`#1E6B3A` on `#E6F4EA`), Medium (`#B45309` on `#FEF3C7`), High (`#B91C1C` on `#FEE2E2`)—never conveyed by color alone.

```yaml
colors:
  lilac-mist: "#E7C9EA"
  peach-blush: "#F1DDD6"
  canvas-fade: "#F2F1F3"
  lime-pulse: "#C9DB7A"
  on-lime-pulse: "#17161A"
  ink-black: "#17161A"
  priority-low: "#1E6B3A"
  priority-low-bg: "#E6F4EA"
  priority-medium: "#B45309"
  priority-medium-bg: "#FEF3C7"
  priority-high: "#B91C1C"
  priority-high-bg: "#FEE2E2"
  success: "#1E6B3A"
  on-success: "#FFFFFF"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  error-container: "#FFDAD6"
  on-error-container: "#93000A"
  light:
    primary: "#17161A"
    on-primary: "#FFFFFF"
    primary-container: "#2C2A30"
    on-primary-container: "#F2F1F3"
    secondary: "#56650F"
    on-secondary: "#FFFFFF"
    secondary-container: "#C9DB7A"
    on-secondary-container: "#17161A"
    tertiary: "#6E5672"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#F8D9FA"
    on-tertiary-container: "#27142C"
    background: "#F2F1F3"
    on-background: "#17161A"
    surface: "#F2F1F3"
    on-surface: "#17161A"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F8F7F9"
    surface-container: "#EEEDEF"
    surface-container-high: "#E5E4E7"
    surface-variant: "#E5E1E7"
    on-surface-variant: "#5A5860"
    outline: "#79767B"
    outline-variant: "#D5D2D8"
  dark:
    primary: "#E5E1E7"
    on-primary: "#17161A"
    primary-container: "#2C2A30"
    on-primary-container: "#F2F1F3"
    secondary: "#C9DB7A"
    on-secondary: "#17161A"
    secondary-container: "#404C00"
    on-secondary-container: "#E7FA95"
    background: "#17161A"
    on-background: "#F2F1F3"
    surface: "#17161A"
    on-surface: "#F2F1F3"
    surface-container-lowest: "#1F1E24"
    surface-container-low: "#26252B"
    surface-container: "#2E2D34"
    surface-container-high: "#38373F"
    on-surface-variant: "#C9C5CB"
    outline: "#938F95"
    outline-variant: "#48464B"
```

## Typography

**Plus Jakarta Sans** is used across all display, headline, body, and UI label roles for its geometric warmth, generous x-height, and crisp numeral clarity. Two-line hero titles pair a lighter first line (`font-normal` or `font-medium`) with a bold second line (`font-bold` or `font-extrabold`) to create effortless visual hierarchy. All currency values (`৳`) and metrics use `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: -0.8px
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.6px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: -0.3px
  title-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: -0.1px
  body-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.2px
```

## Layout & Spacing

Mobile-first single-column fluid layout (`390px` viewport) with generous `20px` horizontal page margins and `16px–24px` vertical rhythm between cards. All interactive touch targets—including round top icon buttons, chips, and list rows—maintain a minimum `44px` hit area.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 32px
  page-margin: 20px
```

## Elevation & Depth

Surfaces rely on **tonal contrast against the pastel atmospheric canvas** and **very soft ambient shadows** (`0 8px 24px -4px rgba(23, 22, 26, 0.05)`). Avoid heavy drop shadows or harsh 1px dark borders on cards. Floating pill navigation bars use elevated white surfaces with subtle ambient lift.

## Shapes

Generous, friendly curvature defines every element: white cards use `22px` to `28px` corner radii (`rounded-lg` / `rounded-xl`), input fields use `16px–20px` (`rounded-md` / `rounded-lg`), and all primary buttons, chips, icon buttons, and floating bottom bars use full pill geometry (`rounded-full`).

```yaml
rounded:
  sm: 10px
  DEFAULT: 16px
  md: 20px
  lg: 24px
  xl: 28px
  full: 9999px
```

## Motion & Micro-interaction

Interactions feel soft, responsive, and unhurried. Tap feedback settles in `120ms`, while onboarding slides and modal sheets glide in over `260ms` with gentle deceleration.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 260ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone:** Warm, reassuring, clear, and concise. Avoid corporate jargon or buzzwords.
- **Capitalisation:** Sentence case for headings, labels, and button text; Title Case only for proper nouns like `LifePocket`.
- **Two-Line Headings:** Main screen and onboarding titles split naturally across two lines, with the first line in light/regular weight and the second line bolded for emphasis.
- **Action Labels:** Use clear, single-action verb phrases (`Create Account`, `Sign In`, `Send Reset Link`, `Verify & Continue`, `Get Started`).
- **Currency & Numbers:** Always format currency with the Taka symbol `৳` and `tabular-nums` (e.g., `৳12,450`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
