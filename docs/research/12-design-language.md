# 12 — Design language

Extracted from the live production CSS (2 chunks, `reactapp-mzoq0j74.css` 247KB +
`componentRequires-bdjbu3qk.css` 24KB), the live dark theme (computed styles, O), and
the font CSS at `fonts.boords.com`. Raw artifacts: `evidence/boords-theme-vars-dark.json`
(181 live dark tokens), `evidence/boords-fonts.css`.

## 1. Theming

Three themes: **Dark (default in the demo — O: `dark` class on `<body>`)**, Light
(`:root, .theme-light` block in CSS), System (follows OS; `settings.appearance`:
Light / System / Dark, tooltips "Light"/"System"/"Dark").

Token values are **channel triples** (`--color-x: R G B`) composed as
`rgb(var(--color-x))` — so dark/light themes swap only the number lists. Dark values
below (O, live computed); the light `:root` block (S) differs for: `--color-page:
255 255 255`, `--color-accent: 12 12 12` (vs dark `229 226 223`),
`--color-fg-on-bright: 18 18 18`, `--color-fg-on-dark: 255 255 255`, plus the
brand-yellow family flips to darker tints (`--color-brand-yellow-dark: 183 122 30` in
light). The premium/trial/brand scales and field-option palette are **identical across
themes** (semantic colors, not theme-scoped).

## 2. Token inventory (dark theme, live — complete, 181 vars)

### Surfaces & page

| Token | RGB | Hex | Use |
|---|---|---|---|
| `--color-page` | 15 14 13 | `#0F0E0D` | app background |
| `--color-surface` | 31 30 28 | `#1F1E1C` | panels/cards |
| `--color-surface-light` | 27 26 24 | `#1B1A18` | |
| `--color-surface-frame` | 36 35 33 | `#242321` | frame cards |
| `--color-surface-add_frame` | 46 44 43 | `#2E2C2B` | add-frame tiles |
| `--color-surface-selected_frame` | 59 57 54 | `#3B3936` | selected frame |
| `--color-surface-raised` | 23 22 20 | `#171614` | toolbars/tabs bar |
| `--color-surface-overlay` | 41 39 38 | `#292726` | overlays |
| `--color-surface-inverse` | 246 246 240 | `#F6F6F0` | inverse (light) surface |
| `--color-surface-success` | 23 53 38 | `#173526` | |
| `--color-surface-warning` | 62 45 21 | `#3E2D15` | |
| `--color-surface-critical` | 67 31 31 | `#431F1F` | |

### Text / type

| Token | RGB | Hex |
|---|---|---|
| `--color-fg` | 229 226 223 | `#E5E2DF` (warm off-white) |
| `--color-type-subdued` | 146 144 140 | `#92908C` |
| `--color-type-disabled` | 109 107 105 | `#6D6B69` |
| `--color-type-inverse` | 23 22 20 | `#171614` |
| `--color-type-green` | 115 189 119 | `#73BD77` |
| `--color-type-orange` | 244 169 100 | `#F4A964` |
| `--color-type-purple` | 157 153 237 | `#9D99ED` |
| `--color-type-violet` | 213 125 227 | `#D57DE3` |
| `--color-accent` | 229 226 223 | `#E5E2DF` |

### Borders & form

| Token | RGB | Hex |
|---|---|---|
| `--color-border` | 44 43 41 | `#2C2B29` |
| `--color-border-mid` | 60 59 57 | `#3C3B39` |
| `--color-border-dark` | 132 130 127 | `#84827F` |
| `--color-border-inverse` | 166 164 162 | `#A6A4A2` |
| `--color-border-frame` | 41 40 38 | `#292826` |
| `--color-form` | 74 72 70 | `#4A4846` (input bg) |
| `--color-form-active` | 132 130 127 | `#84827F` (focus ring) |
| `--color-form-disabled` | 57 56 54 | `#393836` |
| `--color-form-disabled-bg` | 26 25 24 | `#1A1918` |
| `--color-form-error` | 237 117 110 | `#ED756E` |

### Actions & icons

| Token | RGB | Hex |
|---|---|---|
| `--color-action-primary` | 229 226 223 | `#E5E2DF` (button = fg; text-on = inverse) |
| `--color-action-primary-hover` | 211 208 205 | `#D3D0CD` |
| `--color-action-primary-disabled` | 60 58 56 | `#3C3A38` |
| `--color-action-secondary` | 53 52 50 | `#353432` |
| `--color-action-secondary-hover` | 62 61 59 | `#3E3D3B` |
| `--color-action-secondary-disabled` | 36 35 33 | `#242321` |
| `--color-action-hover` | 205 202 198 | `#CDCAC6` |
| `--color-action-hover-background` | 47 46 44 | `#2F2E2C` |
| `--color-action-destructive` | 237 117 110 | `#ED756E` |
| `--color-action-destructive-hover` | 249 143 135 | `#F98F87` |
| `--color-action-destructive-hover-background` | 59 28 27 | `#3B1C1B` |
| `--color-icon` | 229 226 223 | `#E5E2DF` |
| `--color-icon-hover` | 192 189 185 | `#C0BDB9` |
| `--color-icon-subdued` | 107 104 102 | `#6B6866` |
| `--color-icon-disabled` | 78 77 75 | `#4E4D4B` |

### Brand palette (theme-invariant)

| Family | Tokens (hex, light/dark) |
|---|---|
| Blue | `brand-blue` 6CBCF4, `brand-blue-25` 173142, `brand-blue-vivid` 4F93DC, `brand-blue-dark` 9FD1F8 |
| Yellow | `brand-yellow` F4BD64, `brand-yellow-25` 383226, `brand-yellow-vivid` E8AA42, `brand-yellow-dark` EFB664, `brand-yellow-darker` F5D293, `brand-yellow-muted` 2D2A23, `brand-yellow-light` 25231F |
| Pink | `brand-pink` E37D9B, `brand-pink-25` 42232D, `brand-pink-vivid` D44B74, `brand-pink-dark` F1B3C5, `brand-pink-text` F1B3C5 |
| Green | `brand-green-25` 153524, `brand-green-vivid` 57BB66, `brand-green-dark` 83D494, `brand-green-text` 8FD89E |
| Decorative (deep tints for illustrations/cards) | `decorative-blue` 123D52, `-grey` 494746, `-orange` 52311A, `-pink` 512A37, `-violet` 452C51 |
| `teamonly` | EBB6C00 → `#EB6C00` (orange; "team-only" badge) |

### Semantic scales (theme-invariant)

- **Premium (purple)** `--color-premium-50…950`: light `F2F4FB → 282541`; dark flipped
  `1B1E2E → ECEAFE` (50: `#1B1E2E`, 100 `#242838`, 200 `#303449`, 300 `#454A6F`,
  400 `#6364A2`, 500 `#8987DB`, 600 `#9D98F2`, 700 `#B6B2F2`, 800 `#C8C6FF`,
  900 `#D8D7FF`, 950 `#ECEAFE`) — used for premium/Pro badges
- **Trial (amber)** `--color-trial-50…950`: light `FFFAEB → 461802`; dark flipped
  (`241F0E → FFE4B9`) — trial-state banners/badges
- **Player** `--color-player-waveform-accent` 888683 (`#888683`)

### Field-option palette (theme-invariant; per-field custom colors)

10 colors, each `-bg`/`-fg` pair: blue `#293344/#91BDE0`, brown `#42342B/#D4B38C`,
gray `#393939/#B4B4B4`, green `#263C2B/#8CCE90`, orange `#462F21/#FFAD7B`,
pink `#432D36/#EBA8BE`, purple `#363048/#B4A6EC`, red `#452B2B/#F7A09F`,
yellow `#403923/#E6C583`, (plus the 4 above = 9 listed + gray). These are the
frame-field status/color chip options.

### Layout & motion

| Token | Value |
|---|---|
| `--layout--banner--height` | `3em` (top banner) |
| `--layout--sidebar` | `420px` (right settings/comments sidebar) |
| `--margin-paragraph-bottom` | `.6em` |
| `--state-press-1/2/3` | `.05 / .10 / .15` (press-state overlay opacities) |
| `--shadow-custom` | `0 0 0 1px rgba(255,255,255,.07), 0 24px 64px rgba(0,0,0,.6), 0 8px 16px rgba(0,0,0,.4)` (modal/drawer elevation) |

Drawer/modal motion (S, framer-motion constants in the entry chunk):
open `duration .5s, ease [.32,.72,0,1]`; exit `.28s`; backdrop `.16s`,
`backdrop-filter blur(0→1px)`, opacity `0→.55`.

## 3. Typography (O + S)

- **UI face: `matter`** (custom webfont, `fonts.boords.com/blackbird/`): 3 faces —
  regular, regular italic, medium (mapped `font-weight: bold`). `font-display:
  fallback`. Live computed body font:
  `matter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica
  Neue", Arial, "Noto Sans", sans-serif, {emoji stacks}` (O)
- **Display/logo face: `abc_ginto_nordmedium`** (Ginto Nord Medium) — used for brand
  wordmark/display contexts
- All headings (O: h1) use the same `matter` stack — the app does not use a separate
  display face for headings

## 4. Component anatomy (O + S)

- **Buttons**: primary = `--color-action-primary` fill (off-white on dark) with
  `--color-type-inverse` text; hover → `action-primary-hover`; disabled →
  `action-primary-disabled`. Secondary = `--color-action-secondary` fill. Destructive
  = `#ED756E` with its own hover pair. Press feedback via `--state-press-*` overlays
- **Inputs**: `--color-form` bg, `--color-form-active` focus border, `form-error`
  red; disabled variants present
- **Tabs**: `role=tablist` with `bg-surface-raised` track; active tab raised (see
  animatic-tab trap note, doc 01)
- **Dropdowns**: headlessui; chevron toggle (`useChevron`); the Export drawer is a
  220px multi-panel (O)
- **Badges/pills**: rounded-md pill anatomy for lesson pills and plan tags; premium
  badge = purple scale, trial = amber scale, team-only = `#EB6C00`
- **Cards**: `--color-surface` bg + `--color-border` 1px; selected frame =
  `--color-surface-selected_frame`
- **Modals**: `--shadow-custom` elevation over `.55`-opacity blurred backdrop

## 5. Accessibility (O)

- ARIA: `role=tablist`/`role=tab`, `aria-label` on all header icon buttons ("Export",
  "Share storyboard"), `aria-hidden` on decorative overlay duplicates (gotcha:
  animatic tab exists twice — one aria-hidden; automation must target the real
  `role=tab`)
- Keyboard: full shortcut set (§11.5), focus-visible rings via `--color-form-active`
- Color contrast: fg `#E5E2DF` on page `#0F0E0D` ≈ 15:1 (AA/AAA pass); subdued
  `#92908C` ≈ 6.4:1

## 6. Iconography (O + S)

Inline SVG icon set (lucide-class stroke icons, 1.5px stroke, currentColor =
`--color-icon`); frame fields carry icon ids (`mic` for Voiceover, `action` for
Action); status pills use color fills from the field-option/semantic scales.
