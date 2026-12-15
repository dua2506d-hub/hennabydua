---
name: "HennaByDua — Luxury Mehndi Atelier"
description: "Editorial luxury design system for HennaByDua, pairing deep botanical forest green, muted sage, warm cream, beige, and antique gold accents inspired by the brand's lotus-and-leaf emblem."
---

## Overview

HennaByDua is a bespoke mehndi atelier specializing in intricate bridal, engagement, traditional, and contemporary henna artistry as well as certified professional training. The interface evokes the serenity of a private bridal studio: unhurried editorial pacing, tactile cream and warm beige surfaces, deep botanical forest green anchors, muted sage accents, and delicate antique-gold details drawn directly from the HennaByDua lotus emblem.

The design style blends **Editorial Minimalism** with **Tactile Craft**. Generous breathing room, crisp serif headlines in Cormorant Garamond, and warm neutral tonal layering keep high-resolution mehndi photography as the undisputed focal point while guiding brides, event clients, and aspiring artists effortlessly toward booking or enrollment.

## Colors

The palette is anchored in the warm ivory, antique gold, and deep umber of the HennaByDua logo, harmonized with deep botanical green and muted sage.

- **Primary (Deep Forest Green):** Used for primary conversion CTAs, active navigation indicators, and high-emphasis editorial bands.
- **Secondary (Muted Sage Green):** Used for subtle category tags, botanical accents, secondary badges, and calm supporting surfaces.
- **Surfaces (Warm Cream & Beige):** Layered tonal tiers (`surface` through `surface-container-highest`) separate sections naturally without heavy borders.
- **Gold Accent:** Drawn from the logo's metallic lotus and wreath; reserved for delicate hairline dividers, rating stars, heirloom badges, and hover highlights.

```yaml
colors:
  gold-accent: "#C5963B"
  gold-soft: "#FFEED8"
  gold-deep: "#7C5800"
  henna-umber: "#5C2E14"
  light:
    primary: "#062516"
    on-primary: "#FFFFFF"
    primary-container: "#1D3B2A"
    on-primary-container: "#E8F5EC"
    secondary: "#4E644B"
    on-secondary: "#FFFFFF"
    secondary-container: "#D9E8D4"
    on-secondary-container: "#21351F"
    tertiary: "#7C5800"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#FFDEA8"
    on-tertiary-container: "#271900"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#410002"
    background: "#FFF8F3"
    on-background: "#211B10"
    surface: "#FFF8F3"
    surface-dim: "#E6D8C7"
    surface-bright: "#FFF8F3"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FFF2E2"
    surface-container: "#FAECDA"
    surface-container-high: "#F4E6D4"
    surface-container-highest: "#EFE0CF"
    on-surface: "#211B10"
    surface-variant: "#E6DDD0"
    on-surface-variant: "#4E4539"
    outline: "#727973"
    outline-variant: "#D2C5B4"
    inverse-surface: "#1D3B2A"
    inverse-on-surface: "#FDEFDD"
    inverse-primary: "#ADCFB7"
    shadow: "#211B10"
    scrim: "#062516"
```

## Typography

**Cormorant Garamond** brings calligraphic, editorial grace to display titles and section headings, echoing the organic curves of bridal mehndi. **PT Sans** provides crisp, highly legible humanist proportions for body copy, navigation, form labels, and service metadata. **Source Code Pro** is reserved for tabular dates, pricing figures, and course durations.

```yaml
typography:
  display-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 56px
    fontWeight: 600
    lineHeight: 62px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.25px
  display-md:
    fontFamily: "Cormorant Garamond"
    fontSize: 44px
    fontWeight: 600
    lineHeight: 50px
    letterSpacing: -0.25px
  display-md-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.2px
  headline-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 42px
    letterSpacing: -0.15px
  headline-lg-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Cormorant Garamond"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "Cormorant Garamond"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "PT Sans"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "PT Sans"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "PT Sans"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "PT Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "PT Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "PT Sans"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0.4px
  label-md:
    fontFamily: "PT Sans"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0.5px
  label-sm:
    fontFamily: "PT Sans"
    fontSize: 11px
    fontWeight: 700
    lineHeight: 14px
    letterSpacing: 0.6px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

The website uses a **12-column Fixed-Max-Width Grid** (`max-w-7xl` / `1280px`) on desktop with generous outer margins, collapsing cleanly to 2-column and single-column fluid layouts on tablet (`768px`) and mobile (`390px`). A consistent 8px spatial rhythm governs all internal card padding and section cadence.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 48px
  section-lg: 80px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies primarily on **tonal surface layering** (`surface` → `surface-container-low` → `surface-container-high`) paired with whisper-soft ambient shadows tinted in deep warm umber (`rgba(33, 27, 16, 0.06)`). Hairline borders (`outline-variant`) are used sparingly on form fields, subtle gold-accented dividers, and interactive cards on hover. Avoid heavy drop shadows or harsh dark outlines.

## Shapes

Smooth, organic rounded corners soften every container and echo the gentle curvature of mehndi motifs. Buttons and filter pills use full pill or soft `12px` radii, while photography frames and editorial cards use `16px` to `24px` corners.

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 28px
  full: 9999px
```

## Motion & Micro-interaction

Motion is unhurried, graceful, and tactile. Hover states on gallery cards and service tiles lift gently with subtle image zoom, while dropdowns and lightbox previews glide in smoothly. All animations respect `prefers-reduced-motion` and animate only `transform`, `opacity`, and color properties.

```yaml
motion:
  state-change:
    duration: 180ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of Voice:** Warm, poised, artistic, and welcoming—like a sought-after bridal henna artist speaking directly to a bride-to-be. Avoid generic tech buzzwords.
- **Capitalisation:** Title Case for editorial display headings and navigation items; Sentence case for body copy, form labels, and descriptions.
- **Terminology:** Consistently use "Mehndi" and "Henna" naturally ("Bridal Mehndi", "Organic Henna", "Atelier", "Consultation").
- **Action Labels:** Specific, conversion-focused verb phrases ("Book Appointment", "Explore Gallery", "Reserve Bridal Date", "Enroll in Course", "Chat on WhatsApp").
- **Numbers & Dates:** Tabular figures for pricing, hours, and dates (e.g., `24–48 hrs stain`, `6 Weeks`, `$450+`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
