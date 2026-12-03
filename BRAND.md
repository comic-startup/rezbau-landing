# Rezbau Labs — Brand

Rezbau Labs is a group of young professionals who got together to solve problems, starting with a passion project for comic collectors. The identity starts from the logo: a black panel with a turquoise "R" and a white dot. Around it, the brand borrows from the printed comic (panels, ink, halftone, caption boxes) without leaving behind the clean look of a software brand.

**Voice:** reader to reader. Friendly, direct and specific. No corporate filler, no hype.

> **Status:** approved (2026-11-30). Logo and base palette supplied by Rezbau; derived colors, type and visual system approved. The public name is **Rezbau Labs**.

---

## Logo

| File | Use |
|---|---|
| `assets/brand/logo-primary.png` | Main logo (black icon + "Rezbau" + "LABS" badge) on light backgrounds |
| `assets/brand/logo-on-dark.png` | Logo on dark backgrounds (turquoise icon + "Rezbau" white + "Labs" turquoise) |
| `assets/logo-icon-ink.svg` | Vector icon: black square, turquoise R. On light backgrounds |
| `assets/logo-icon.svg` | Vector icon: turquoise square, black R. On dark backgrounds and as the favicon |
| `assets/brand/icon.png`, `icon-on-teal.png` | Original icons (raster) |

- The SVG icons are a reconstruction of the original PNG (it matches 99.8% pixel for pixel).
- **Wordmark:** "Rezbau" in Poppins Bold. "LABS" in Poppins Bold, uppercase with wide tracking, on a turquoise badge with 12 px radius; or "Labs" in Poppins Light, turquoise, on dark backgrounds.
- **The dot:** the white dot on the R is the visual signature. On the site it shows up as halftone texture (the dots of comic printing) and as the bullet in lists.
- **Clear space:** at least ¼ of the icon's width on each side.
- **Minimum size:** icon at 16 px (favicon). Below 24 px, the icon alone, without the wordmark.
- **Don't:** recolor the icon outside the two official versions, rotate it, add a gradient or a shadow to it, or put it on a photo without a solid background.

---

## Color

Colors are only used through the semantic tokens in `tokens.css` (`--color-*`). The base palette (`--rz-*`) is only there to define them.

### Logo palette (supplied)

| Name | Hex | Role |
|---|---|---|
| **Ink** | `#0A0A0A` | Text, the logo's black panel, borders, hard shadow. Secondary color (black buttons) |
| **Rezbau Teal** · primary | `#1FD1C2` | Brand color: main CTA (with Ink text), fills, highlights. **Not used as text on light backgrounds** |
| **Mint** · accent | `#C4F4EF` | Soft backgrounds, badges, highlighted areas |
| **Paper** · background | `#F2F2EE` | Page background |
| White | `#FFFFFF` | Cards (surface) and the logo's dot |

### Derived colors

| Name | Hex | Role |
|---|---|---|
| Teal 700 | `#0B6E66` | Turquoise **as text** on light backgrounds: links, labels, focus |
| Teal 800 | `#08544E` | Hover for links |
| Teal 300 | `#4CE0D3` | Hover for the turquoise button |
| Caption Yellow | `#FFD84D` | The comic caption box. Fills only, always with Ink text, small doses |
| Gray 700 | `#4A4A45` | Secondary text |
| Gray 600 | `#62625C` | Metadata, captions, footer |
| Gray 300 | `#D6D6CF` | Decorative dividers (not for control borders) |
| Gray 200 | `#E7E7E1` | Alternate sections (sunken) |

**Why yellow:** the logo turquoise works as the cyan and the black as the key plate of four-color printing. Yellow completes the nod to print and is the color of the caption box in comics. It stays an occasional detail so it doesn't compete with the turquoise.

### States

| State | Light | Dark |
|---|---|---|
| Success | `#1A7346` | `#5CCB8A` |
| Warning | `#8A5A00` | `#F2B84B` |
| Error | `#B42318` | `#FF8A7A` |
| Info | `#1D5FA8` | `#7FB2FF` |

### Dark mode

It switches with `prefers-color-scheme` (or by forcing `data-theme="dark"`). Background Ink `#0A0A0A`, surface `#161615`, text Paper `#F2F2EE`, muted `#BDBDB6`, subtle `#9A9A93`. Turquoise can be text here (10.3:1), and the hard shadow becomes turquoise, like the logo version for dark backgrounds.

### Contrast (WCAG 2.2)

Measured with the WCAG relative luminance formula. AA = 4.5:1 for normal text; 3:1 for large text and UI components.

| Pair (light) | Ratio | | Pair (dark) | Ratio |
|---|---|---|---|---|
| Ink / Paper | 17.6 | AAA | Paper / Ink | 17.6 |
| Gray 700 / Paper | 7.9 | AAA | Muted / background | 10.5 |
| Gray 600 / Paper | 5.5 | AA | Subtle / background | 7.0 |
| Gray 600 / Sunken | 4.9 | AA | Subtle / surface | 6.4 |
| Ink / Teal (CTA) | 10.3 | AAA | Teal / background (text) | 10.3 |
| Ink / Teal 300 (CTA hover) | 12.2 | AAA | Teal / surface | 9.5 |
| Teal 700 / Paper (link) | 5.4 | AA | Mint / dark accent `#123F3B` | 9.7 |
| Teal 700 / White | 6.1 | AA | Ink / Teal (CTA) | 10.3 |
| Teal 700 / Mint | 5.1 | AA | | |
| Teal 700 / Sunken | 4.9 | AA | | |
| Paper / Ink (black button) | 17.6 | AAA | | |
| Ink / Mint | 16.5 | AAA | | |
| Ink / Yellow | 14.3 | AAA | | |
| States / Paper | 5.2–5.9 | AA | States / background | 8.1–11.1 |

**Restrictions:**
- Teal `#1FD1C2` **is never text on light backgrounds** (1.7:1). As text, use Teal 700.
- White text on turquoise fails (1.9:1). On turquoise, always Ink.
- Yellow is a fill only, never text or a border.
- `--color-border` is decorative. Borders that identify a control use `--color-border-strong`.

---

## Typography

Each role always uses the same font and weight. No other font or weight is used anywhere.

| Role | Font | Settings |
|---|---|---|
| Titles (h1–h3, logo) | **Poppins 700** (the logo's font) | tracking −0.035em, line height 1.04–1.2 |
| Controls (buttons, nav, labels, badges, data values) | **Poppins 600** | Badges in caps with +0.18em tracking, like "LABS". Nothing else in caps |
| Secondary interface text (field names, notes, footer) | **Poppins 400** | Anything inside an interface (the app, tables, lists) is Poppins |
| Prose (paragraphs) | **Source Serif 4 400** | 17–19 px, line height 1.6, max width 62ch. Only for running text |

**Why:** Poppins comes from the logo, so the titles speak with the same voice as the mark. Source Serif 4 gives the voice of a page that is read, which is the editorial nod. The pairing of a geometric sans for titles with a serif for reading keeps it professional. Both are open source (SIL OFL) and are **self-hosted** (`assets/fonts/`, `woff2`, Latin subset), with no requests to third parties: Poppins 400/600/700 and Source Serif 4 with the optical size fixed at 20 (≈56 KB in total). Each one has a fallback with adjusted metrics (`Poppins Fallback`, `Source Serif Fallback`) so the text doesn't jump when the font loads.

### Scale (fluid)

| Token | Range | Use |
|---|---|---|
| `--text-hero` | 42 → 92 px | Hero title |
| `--text-3xl` | 36 → 64 px | Section titles |
| `--text-2xl` | 28 → 42 px | Subtitles |
| `--text-xl` | 22 → 30 px | Card titles |
| `--text-lg` | 19 → 23 px | Lead paragraph |
| `--text-base` | 17 → 19 px | Body |
| `--text-sm` | 15 px | UI, footer |
| `--text-xs` | 13 px | Labels in caps |

---

## Visual system

- **Panels:** cards with a 3 px Ink border, 20 px radius (the rounded square of the icon) and a hard shadow with no blur (`--shadow-print`). A comic panel, not a floating SaaS card.
- **Halftone:** a dot pattern (the logo's dot repeated) at low opacity, only as background texture in the hero and the CTA. Never behind running text.
- **Badges:** like the logo's "LABS": rounded rectangle, Poppins 600 in caps with wide tracking.
- **Caption box:** the yellow block, for one short highlight per screen at most.
- **Motion:** short and functional (140–480 ms, ease-out). Everything is turned off with `prefers-reduced-motion`.
- **Forbidden:** logos, characters or trade dress from publishers (DC, Marvel, etc.); onomatopoeia like "POW!"; soft gradients and glassmorphism; stock images.
