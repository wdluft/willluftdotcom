# willluft.com design system

The site looks like a comic book printed on cheap paper. Four process inks (cyan, magenta, yellow and a near-black "key") are printed slightly off register on a night-sky page. The influence is *Into the Spider-Verse*, but only its print techniques: no spiders, characters, logos or film artwork.

Everything here is vanilla CSS in [`site/css/site.css`](site/css/site.css), loaded after [Graffiti](https://graffiti-ui.com/) 4.30.0 ([`site/css/graffiti.css`](site/css/graffiti.css), never edited). The values live in `:root` at the top of `site.css`. This guide explains them and the rules around them; if the two disagree, the CSS is right and this file needs updating.

## Ground rules

1. **Readability beats effect.** Body text is always plain: no offsets, rotation or texture behind it.
2. **Effects are decorative.** Anything that only adds style (scrawls, the big 404) gets `aria-hidden="true"`. Real content stays real HTML: lists are `<ul>`, labels over sections are headings.
3. **Motion is optional.** Every transition and animation sits inside `@media (prefers-reduced-motion: no-preference)`. Hover effects sit inside `@media (hover: hover) and (pointer: fine)`.
4. **Use Graffiti, override it with tokens.** Graffiti's rules all live in `@layer`s, so plain rules in `site.css` win without `!important` or extra specificity. Prefer setting Graffiti's tokens over fighting its rules.
5. **Dark only.** `color-scheme: dark` makes Graffiti's `light-dark()` resolve to its dark values. There is no light theme.

## Color

| Token | Hex | Name | Use |
|---|---|---|---|
| `--ink` | `#0b0a12` | Key Ink | Page background; borders; text on light panels |
| `--panel` | `#1c1733` | Night Panel | Fill behind photos while they load |
| `--cyan` | `#66d9e8` | Print Cyan | Links, nav, home card, headshot ring, left heading offset |
| `--magenta` | `#ff4fa3` | Offset Magenta | Hard shadows, right heading offset, current-page underline, halftone dots |
| `--yellow` | `#ffd43b` | Caption Yellow | Caption boxes, buttons, hover color, focus ring, scrawls |
| `--paper` | `#fff4d6` | Newsprint | Body text; sticker fills; panel outlines |

Graffiti's tokens are mapped onto these: `--bg-dark: var(--ink)`, `--fg-dark: var(--paper)`, `--primary: var(--cyan)`, `--accent: var(--primary)`. `--highlight: var(--yellow)` is the hover color for links and nav.

### Contrast (WCAG 2)

| Text on background | Ratio | Allowed for |
|---|---|---|
| Paper on Ink | 18.0 | Anything |
| Ink on Paper | 18.0 | Anything |
| Yellow on Ink / Ink on Yellow | 13.8 | Anything |
| Cyan on Ink / Ink on Cyan | 11.9 | Anything |
| Paper on Panel | 15.7 | Anything |
| Magenta on Ink | 6.5 | Accents only (see below) |
| Paper on Cyan | 1.5 | **Never text** |
| Magenta on Cyan | 1.8 | **Never text** |
| Yellow on Cyan | 1.2 | **Never text, never a focus ring** |

- Magenta passes AA, but at body sizes it vibrates against the dark page. Keep it for shadows, underlines and dots.
- Inside the cyan home card, text and focus rings are Ink. The card sets `--focus-ring: 3px solid var(--ink)` because the site's yellow ring would be invisible there.
- The Paper offset on the home heading is decoration behind Ink letters, so its low contrast doesn't matter.

## Type

| Token | Font | Use |
|---|---|---|
| `--font-display` | Bowlby One, then Impact / Arial Black | `h1`, `h2`, the WL wordmark, the big 404 |
| `--font-tag` | Permanent Marker, then Comic Sans MS / cursive | Scrawls only, at most one per page |
| `--font-mono` | ui-monospace, Cascadia Mono, Consolas | Caption boxes |
| *(Graffiti's default)* | System sans-serif | Everything else, including all body text |

- Both web fonts are self-hosted Latin subsets in [`site/fonts/`](site/fonts/). Bowlby One is under the SIL Open Font License ([`ofl/bowlbyone/OFL.txt`](site/fonts/ofl/bowlbyone/OFL.txt)); Permanent Marker is under Apache 2.0 ([`apache/permanentmarker/ASF.txt`](site/fonts/apache/permanentmarker/ASF.txt)). Keep the license files next to the fonts.
- Both are single-weight. `font-weight: 400` and `font-synthesis: none` stop the browser from faking bold or italic versions.
- `font-display: swap` shows fallback text immediately. Every page preloads Bowlby One, since it's the first thing you see. The path is relative to the page (`../fonts/` on subpages, `/fonts/` on the 404):

  ```html
  <link rel="preload" href="fonts/bowlby-one-latin.woff2" as="font" type="font/woff2" crossorigin />
  ```

  `crossorigin` is required even on the same site: fonts are always fetched in CORS mode, and without it the preload is downloaded twice.

### Heading size

Headings scale with the width of their container, not the window, so the longest one ("Leathercraft") always fits its column:

```css
.page, .feature, .about-text { container-type: inline-size; }
h1 { font-size: clamp(2rem, 12cqi, 6.5rem); }   /* 1cqi = 1% of the container's width */
```

A new wrapper around an `h1` needs `container-type: inline-size`, or `cqi` falls back to the nearest ancestor that has it (or the viewport).

Body paragraphs on content pages are `1.15rem` with `line-height: 1.65`, and at most `42rem` wide.

## Spacing and layout

- **Spacing:** use Graffiti's vertical-space scale: `--vs-xs` 0.25rem, `--vs-s` 0.5rem, `--vs-base` 1rem, `--vs-m` 1.5rem, `--vs-l` 2rem, `--vs-xl` 4rem.
- **Page padding:** `--page-padding` is 3rem, or 1.25rem at 768px and narrower.
- **Content width:** `--max-content-width` is 768px. The About page widens to 70rem, and Leather and 404 to 65rem.
- **Graffiti layout classes in use:** `.header` (the site header), `.stack` (vertical rhythm, gap set by `--gap`), `.cluster` (wrapping row), `.grid`, `.no-list`, `.visually-hidden`.
- **Breakpoints:** `768px` (phone: smaller padding, centered header, no card rotation, 2-column gallery) and `60rem` (two-column About and 404).

## Motifs

### Off-register print

The signature effect: a heading's cyan and magenta "plates" print slightly out of line with the main ink. It's a pair of hard `text-shadow`s sized in `em`, so it scales with the text. Four custom properties control it, so variants only change variables:

```css
h1 {
  --offset: 0.04em;
  --offset-left: var(--cyan);
  --offset-right: var(--magenta);
  --offset-y: 0;
  text-shadow:
    calc(var(--offset) * -1) 0 var(--offset-left),
    var(--offset) var(--offset-y) var(--offset-right);
}

.feature h1 {            /* on the cyan card: one diagonal Paper shadow */
  --offset-left: transparent;
  --offset-right: var(--paper);
  --offset-y: var(--offset);
}
```

The same idea appears on the WL wordmark (`0.06em`), the big 404 (`0.05em`), the magenta disc behind the headshot ring, and the favicon. Turn it off with `text-shadow: none` where a heading sits inside a light panel (the 404 speech bubble).

### Hard shadows and panels

Comic panels have an Ink border, a Paper outline and a solid shadow with no blur: `box-shadow: X X 0 var(--magenta)`. Hover or focus lifts the panel up-left and swaps the shadow to cyan, as if it rose off the page.

### Halftone dots

`<body class="halftone">` adds magenta dots in a soft-edged patch behind the page (home and 404 only). They're a fixed `::before` at `z-index: -1` and must never sit directly behind body text, only behind solid panels or empty space.

### Rotation

Small tilts give a hand-placed feel: `-1.5deg` on caption boxes, `-2deg` on the home card, `-4deg` on scrawls, the home card's caption and the big 404. Only decoration and short labels rotate, never paragraphs. The home card stops rotating at 768px and narrower.

### Motion "on twos"

Animation in the film holds each drawing for two frames, so movement looks stepped, not smooth. Transitions use `--on-twos: 250ms steps(3, end)`: three held positions instead of a slide. Use it for `translate`, `color`, `box-shadow` and `background-color`, always inside the reduced-motion query.

Movement uses the individual `translate` and `rotate` properties, not `transform`, so a hover `translate` doesn't wipe out a component's `rotate`.

Pages cross-fade with cross-document view transitions (`@view-transition { navigation: auto; }`, 0.5s), also inside the reduced-motion query.

## Components

| Class | What it is | Where |
|---|---|---|
| `.wordmark` | "WL" home link in the header, off-register | Every page |
| `.caption` | Yellow narrator box: mono, uppercase, Ink border, magenta shadow | About headings, home card |
| `.feature-caption` | A `.caption` pinned over the home card's corner | Home |
| `.scrawl` | Hand-lettered yellow note, decorative | About, Leather |
| `.feature` | The cyan comic-panel card | Home |
| `.chips` | Tagline as sticker labels; a chip with a link is yellow | Home |
| `.social a` | 3rem square sticker buttons | Home |
| `.cta` | Yellow sticker button with a magenta shadow | 404 |
| `.leather-grid` | Comic-page photo gallery | Leather |
| `.speech` | Paper speech bubble with a tail | 404 |
| `.big-404` | Outlined off-register numerals, decorative | 404 |
| `.halftone` | Halftone dot background (on `<body>`) | Home, 404 |

### Caption box

A short label (a few words). On About it's the section heading itself, so the outline stays correct for screen readers:

```html
<section aria-labelledby="day-job">
  <h2 class="caption" id="day-job">Day job</h2>
  <p>…</p>
</section>
```

### Scrawl

```html
<p class="scrawl" aria-hidden="true">made by hand</p>
```

At most one per page. It repeats or decorates; it never carries information a reader needs.

### Stickers (`.social a`, `.cta`, `.chips`)

Ink border, flat fill, hard shadow. On hover they lift `-2px -2px` and the shadow grows; on `:active` they press `0.25rem` into their own shadow and the shadow disappears.

Chip links keep a small visual size but get a 44px tap target from an invisible `::after` that grows outwards only when the link is smaller than 44px:

```css
.chips a::after {
  --tap-target-minimum: 44px;
  --inset-by: min(0px, calc((100% - var(--tap-target-minimum)) / 2));
  content: "";
  position: absolute;
  inset: var(--inset-by);
}
```

### Gallery

Three columns (two at 768px and narrower) with `grid-auto-flow: dense`. Every 9th photo becomes a 2×2 splash panel, alternating sides:

```css
.leather-grid li:nth-child(9n + 1)  { grid-column: span 2; grid-row: span 2; }  /* 1, 10, 19… */
.leather-grid li:nth-child(18n + 10) { grid-column: 2 / span 2; }               /* 10, 28… move right */
```

This works for any number of photos, so [`scripts/fetch_instagram.py`](scripts/fetch_instagram.py) can replace the list at deploy time without knowing about the layout. Keep it that way: the script writes plain `<li><a href="…"><img …></a></li>` items between the `<!-- instagram:start -->` and `<!-- instagram:end -->` markers.

Panels use `overflow: hidden` to crop photos to squares, which would also clip a focus ring drawn on the link. So focus is shown on the panel instead:

```css
.leather-grid a:focus-visible { outline: none; }
.leather-grid li:has(:focus-visible) { outline-color: var(--yellow); /* plus the hover lift */ }
```

### Speech bubble

A Paper box with a rounded border and a tail made from a rotated square (`::after`) with borders on two sides. Headings inside drop the off-register shadow.

## Accessibility checklist

- Focus ring: `--focus-ring: 3px solid var(--yellow)` with `--focus-ring-offset: 4px` site-wide; Ink inside the cyan card; on the gallery panel rather than the link.
- Every interactive element is at least 44px in at least one direction (nav links are padded to 47px tall; social buttons are 48px).
- The current nav link has `aria-current="page"` and a thick magenta underline, so it isn't marked by color alone.
- Decorative text has `aria-hidden="true"`; the WL wordmark has `aria-label="Will Luft, home"`.
- A skip link comes first on every page. Graffiti 4.30.0 has no `.skip-link`, so `site.css` reveals `.visually-hidden.skip-link` on focus.
- Check each change at 320, 375, 768, 1024 and 1440px wide: no sideways scrolling, and every `h1` fits its column.

## Gotchas

- **Class names Graffiti already uses.** Graffiti ships components called `.tag`, `.button` and `.bubble`, and those rules apply to any element with the class. That's why the site uses `.scrawl`, `.cta` and `.speech`. Before naming a new class, search `graffiti.css` for it:

  ```bash
  grep -cE "\.newname([^a-z-]|$)" site/css/graffiti.css
  ```

- **Graffiti sizes links separately.** A link inside a sized element can come out a slightly different size; `font-size: inherit` on the link fixes it (see `.chips a`).
- **Favicon.** [`site/favicon.svg`](site/favicon.svg) draws the WL path once and reuses it for the cyan, magenta and Paper layers. It still reads at 16px; check it there after any change.
