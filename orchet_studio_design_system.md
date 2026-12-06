---
name: "ORCHET Studio"
description: "Modern light-mode mobile design system for ORCHET Studio, a friendly and energetic code-to-video editor inspired by modern Chinese super-apps."
---

## Overview

ORCHET Studio is a mobile code-to-video editor where creators describe an idea, copy/paste a prompt, and get a beat-synced video. The visual language follows a **modern Chinese super-app aesthetic** (like Xiaohongshu, Jianying, and Bilibili): a warm off-white canvas (`#F6F5F1`), generous whitespace on an 8pt grid, big rounded white cards with soft ambient shadows, pill buttons, and rounded icons. The tone is friendly, energetic, and clean—content-first with small playful emoji accents (`🔥 ✨ 🎬`) used strictly in section titles, never in body text.

### Do's and Don'ts

- **DO** use the warm off-white canvas (`#F6F5F1`) and crisp white cards (`#FFFFFF`) with soft shadows (`0 6px 20px rgba(28, 27, 26, 0.06)`).
- **DO** use `primary` (`#D93A21` vermilion red) sparingly: main CTA, active tab, selected chip, and key numbers.
- **DO** use `tertiary` (`#14A38B` jade) for ready/synced/OK states, and `secondary` (`#F2A516` amber) for highlights, ratings, and badges.
- **DO** keep photo thumbnails bright, warm, and natural (anime daytime sky, product on clean backdrop, warm film still).
- **DON'T** use dark mode, cyberpunk neon glow, glassmorphism/blur panels, heavy gradients, sharp corners, or thin hairline fonts.
- **DON'T** use purple, violet, indigo, magenta, or pink-purple gradients anywhere (including in photo thumbnails and sunsets).

## Colors

The palette is anchored by a warm off-white paper canvas (`#F6F5F1`), crisp white cards (`#FFFFFF`), deep charcoal ink (`#1C1B1A`), and a signature vermilion red (`#D93A21`) seal-stamp accent. Amber (`#F2A516`) highlights ratings and badges, while jade (`#14A38B`) signals synced and ready states.

```yaml
colors:
  primary: "#D93A21"
  on-primary: "#FFFFFF"
  primary-soft: "#FDE7E2"
  on-primary-soft: "#8A1F10"
  secondary: "#F2A516"
  on-secondary: "#3B2A00"
  secondary-soft: "#FEF3D6"
  on-secondary-soft: "#5C3D00"
  tertiary: "#14A38B"
  on-tertiary: "#2A2A2A"
  tertiary-soft: "#E0F5F1"
  on-tertiary-soft: "#0B5C4E"
  background: "#F6F5F1"
  on-background: "#1C1B1A"
  surface: "#FFFFFF"
  on-surface: "#1C1B1A"
  surface-2: "#F0EEE8"
  on-surface-2: "#1C1B1A"
  ink: "#1C1B1A"
  ink-2: "#6F6B66"
  line: "#E8E5DE"
  inverse: "#1F1D1B"
  on-inverse: "#FFFFFF"
  success: "#1A874D"
  success-soft: "#E3F6EC"
  on-success-soft: "#0F5C33"
  warning: "#AA6700"
  warning-soft: "#FFF2D9"
  on-warning-soft: "#6E4100"
  danger: "#B3261E"
  danger-soft: "#FCE8E6"
  on-danger-soft: "#7A1610"
```

## Typography

Headings use **Plus Jakarta Sans** (700/800) for a rounded, friendly personality. Body copy and labels use **Inter** (400/500/600). Numbers, timecodes, BPM figures, and code prompts use **JetBrains Mono** (500) with tabular figures (`tabular-nums`).

Icons: Material Symbols Rounded

```yaml
typography:
  display:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 38px
    letterSpacing: -0.5px
  headline:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 24px
    fontWeight: 800
    lineHeight: 30px
    letterSpacing: -0.25px
  title:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: -0.1px
  title-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 15px
    fontWeight: 700
    lineHeight: 20px
  body:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
  body-medium:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
  caption:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
  label:
    fontFamily: "Inter"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.5px
  mono:
    fontFamily: "JetBrains Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    fontFeature: "tnum"
  mono-sm:
    fontFamily: "JetBrains Mono"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 14px
    fontFeature: "tnum"
```

## Layout & Spacing

Mobile-first 8pt grid with `16px` page margins, `12px` card/grid gaps, and `24px` section gaps. All interactive touch targets are at least `44px` tall. Content sits inside a `390px` mobile container with generous bottom padding (`104px`) to clear the floating pill tab bar.

```yaml
spacing:
  xs: 4px
  sm: 8px
  gap: 12px
  page: 16px
  md: 20px
  section: 24px
  lg: 32px
```

## Elevation & Depth

Cards sit as crisp white surfaces (`#FFFFFF`) on the warm off-white canvas (`#F6F5F1`), paired with a subtle `1px` `#E8E5DE` border and a soft ambient shadow (`0 6px 20px rgba(28, 27, 26, 0.06)`). No glassmorphism or heavy drop shadows. The floating bottom navigation pill uses a slightly stronger soft shadow (`0 10px 28px rgba(28, 27, 26, 0.10)`) to separate cleanly from scrolling feed content.

## Shapes

Generous, friendly corner radii across all containers: `12px` for thumbnails and small tiles, `16px` for inputs and compact cards, `20px`–`24px` for feed and feature cards, `28px` for hero onboarding cards, and `full` (`9999px`) for buttons, chips, badges, and the floating bottom tab bar.

```yaml
rounded:
  sm: 12px
  md: 16px
  lg: 20px
  xl: 24px
  2xl: 28px
  full: 9999px
```

## Motion & Micro-interaction

Motion feels like a soft spring (`200ms`–`240ms`), responsive and tactile without flashy effects. Buttons scale down subtly (`scale(0.98)`) on press. Only `transform`, `opacity`, and color properties are animated.

```yaml
motion:
  press:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  spring:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
```

## Voice & Content Strategy

All UI copy is written in natural, friendly **Bahasa Indonesia** aimed at Indonesian mobile video creators. Headings use sentence case with occasional playful emoji accents (`🔥 ✨ 🎬`) only in section titles. Action buttons use clear verb phrases (*"Buat Video Sekarang"*, *"Gunakan"*, *"Mulai"*). Timecodes, BPM, and technical specs use tabular monospace figures.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
