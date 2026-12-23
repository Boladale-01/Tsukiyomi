---
version: 2.0
name: Tsukiyomi (Nocturnal Editorial Design System)
website: "https://github.com/Boladale-01/Tsukiyomi"
description: "A calm, nocturnal dark-mode reading interface built on deep obsidian ink neutrals (#090B10 to #1C2333), warm serif page titles paired with Josh Puckett's Allo sans-serif interface typeface, one restrained twilight-violet accent (#9D7BFF), strict 4dp spacing, mathematically matched nested corners, and GPU-only ease-out press feedback."

colors:
  background: "#090B10"
  surface-low: "#0F131C"
  surface: "#141926"
  surface-high: "#1C2333"
  surface-highest: "#252E42"
  primary-container: "#261C4A"
  primary: "#9D7BFF"
  on-primary: "#090B10"
  text-primary: "#F8FAFC"
  text-secondary: "#94A3B8"
  hairline: "#1E2638"
  semantic-error: "#F87171"

typography:
  display:
    fontFamily: Serif
    fontWeight: 600
    fontSize: 32px
    lineHeight: 38px
  heading:
    fontFamily: Serif
    fontWeight: 600
    fontSize: 22px
    lineHeight: 28px
  body:
    fontFamily: Allo
    fontWeight: 400
    fontSize: 16px
    lineHeight: 24px
  label:
    fontFamily: Allo
    fontWeight: 500
    fontSize: 14px
    lineHeight: 20px
    fontFeature: "tnum, ss03, ss05"
  caption:
    fontFamily: Allo
    fontWeight: 400
    fontSize: 12px
    lineHeight: 16px
    fontFeature: "tnum, ss03, ss05"

spacing:
  grid: 4px
  page-horizontal: 20px
  tap-target-min: 44px
  section-gap: 16px

rounded:
  cover: 8px
  control: 12px
  card: 16px
  panel: 20px
  pill: 999px

motion:
  easing: "cubic-bezier(0.23, 1, 0.32, 1)"
  press-scale: 0.97
  press-ms: 140
  feedback-ms: 180
  enter-ms: 220
  exit-ms: 160
---

## Principles

- **Quiet chrome, vibrant stories**: Surfaces stay neutral dark obsidian with subtle `1dp` hairlines so manga and webtoon artwork carries the screen's color.
- **Allo + Serif pairing**: Warm Allo sans-serif for every UI control, input, and metadata figure (`tnum` tabular numerals); editorial serif strictly for page and section headings.
- **Strict craft rules**: 4dp grid, `>= 44dp` tap targets, `>= 16sp` text inputs, matched nested corner radii (`inner = outer - padding`), sentence-case labels without uppercase tracking or exclamation marks, and GPU-only transform/opacity transitions.
