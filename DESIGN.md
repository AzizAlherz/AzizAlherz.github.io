# DESIGN.md — Alherz Lab

Design system for the Alherz Lab site. Every page follows this file. Tokens are CSS custom
properties; pages use the names, never raw values.

Direction: **Journal**. Serif headings over a plain sans body, warm paper background, one deep
teal accent, thin rules instead of boxes and shadows. It should read like a well-set journal page:
scholarly, calm, easy to scan. Chosen 2026-12-12 over two alternatives (a Plex sans + mono
"Instrument" look and a rounded green "Field" look). The direction was not derived from a survey of
other sites; it was picked from three rendered samples of this site's own content.

Audience: prospective students, collaborators, and reviewers who want to know what the lab works
on, what it has published, and how to reach it.

## Where the tokens live

| What | File |
|------|------|
| Colors, light | `_sass/theme/_default_light.scss` (`:root`) |
| Colors, dark | `_sass/theme/_default_dark.scss` (`html[data-theme="dark"]`) |
| Fonts, type scale, spacing, shape, widths | `_sass/_tokens.scss` |
| Components | `_sass/layout/_site.scss` |
| Font files | `assets/fonts/source-*.woff2` |

The theme's old `--global-*` variables are mapped onto the tokens below, so the theme partials
that are still imported (tables, code blocks, forms) pick up the same colors.

## Color

One neutral scale, one accent. No second accent, no gradients.

| Token | Light | Dark | Role |
|-------|-------|------|------|
| `--color-bg` | `#fbfaf7` | `#14181c` | Page background |
| `--color-surface` | `#ffffff` | `#1c2126` | Code blocks, the skip link |
| `--color-sunken` | `#f3f1ec` | `#101316` | Footer |
| `--color-text` | `#1b1f24` | `#e8e6e1` | Headings and body text |
| `--color-muted` | `#5a626b` | `#a3abb3` | Secondary text: authors, dates, captions |
| `--color-border` | `#e4e1d9` | `#2b3238` | Hairlines between sections and list rows |
| `--color-border-strong` | `#c9c4b8` | `#3d464e` | Outline of secondary buttons |
| `--color-accent` | `#17647c` | `#6cc3da` | Links, primary button, active nav mark, eyebrow text |
| `--color-accent-hover` | `#0f4c5f` | `#93d6e7` | Hover and active state of the accent |
| `--color-on-accent` | `#ffffff` | `#0e1215` | Text on an accent fill |
| `--color-figure` | `#ffffff` | `#ffffff` | Background behind figures and logos, in both themes |
| `--color-success` | `#2e7d4f` | `#6fcf97` | Notices only |
| `--color-warning` | `#8a5a00` | `#e0b252` | Notices only |
| `--color-error` | `#b3261e` | `#f08a80` | Notices only |

Measured contrast (WCAG): text on bg 15.9 light / 14.3 dark; muted on bg 5.9 / 7.7; muted on
sunken 5.5 / 8.0; accent on bg 6.4 / 8.9; on-accent on accent 6.7 / 9.4. Every text pair is above
4.5:1. Borders are decorative and carry no meaning on their own.

Rules:
- Accent is for things you can click, plus the small eyebrow label. Never for body text or large fills.
- Scientific figures and institution logos always sit on `--color-figure` with a 1px border, so
  they stay legible in dark mode.

## Typography

| Family | Token | Use |
|--------|-------|-----|
| Source Serif 4, weight 600 | `--font-serif` | Headings, publication and course titles, the site name |
| Source Sans 3, weights 400 and 600, italic 400 | `--font-sans` | Everything else |
| System monospace | `--font-mono` | Code only |

Both are self-hosted, subset to Latin, Greek and sub/superscripts (for CO₂, Δ, mol⁻¹), 172 KB in
total. Fallbacks: Georgia for the serif, the system sans for the sans.

| Token | Size | Line height | Use |
|-------|------|-------------|-----|
| `--text-display` | 36 → 54px (fluid) | 1.08 | Homepage H1 only |
| `--text-h1` | 30 → 36px (fluid) | 1.15 | Page titles |
| `--text-h2` | 24 → 27px (fluid) | 1.2 | Section headings |
| `--text-h3` | 20px | 1.3 | Sub-headings, sans 600; entry titles, serif 600 |
| `--text-lead` | 19 → 21px (fluid) | 1.5 | One intro paragraph per page |
| `--text-body` | 17px | 1.6 | Body |
| `--text-small` | 15px | 1.5 | Authors, journal and year, footer |
| `--text-caption` | 13px | 1.4 | Eyebrow labels (uppercase, 0.08em tracking, 600) |

Rules:
- Text is left-aligned. Never justified, never centered in running text.
- Prose is at most `--width-prose` wide (about 70 characters).
- One H1 per page. Headings carry no underline rule; spacing separates them.
- Bold is for a term being defined or the lab member's name in an author list, not for emphasis.
- Chemical formulas use real sub/superscript characters: CO₂, H₂, not CO2.

## Spacing and layout

4px base scale, used for every margin, padding and gap:

`--space-1` 4 · `--space-2` 8 · `--space-3` 12 · `--space-4` 16 · `--space-5` 24 · `--space-6` 32 ·
`--space-7` 48 · `--space-8` 64 · `--space-9` 96 (px)

| Token | Value | Use |
|-------|-------|-----|
| `--width-page` | 1080px | Outer container |
| `--width-prose` | 680px | Running text |
| `--gutter` | 24px, 40px from 768px | Side padding of the container |
| Section spacing | `--space-7` on phones, `--space-8` from 768px | Between page sections |

One column by default. Two columns only where the two sides are different kinds of thing (text
beside a figure, collaborators beside education) or a short grid of equals (research areas,
people). No persistent sidebar. Inner pages keep their content to 800px.
Breakpoints: 600 (publication thumbnail moves beside the text), 768 (navigation collapses below
this), 960 (text-and-figure split).

## Shape and depth

- Radius: `--radius` 4px on buttons, images, figures and logo chips. Nothing is pill-shaped or circular.
- No shadows anywhere.
- Separation comes from whitespace first, a 1px `--color-border` hairline second. The sunken
  background is for the footer only.

## Components

**Header.** Site name in serif on the left, navigation on the right, theme toggle last. The
navigation starts with "Home"; the site name links home too. The current section has a 2px
accent underline. Below 768px the links collapse behind a labelled
"Menu" button and open as a list under the header. The header scrolls with the page. A "Skip to
content" link is the first focusable element.

**Buttons.** 15px sans 600, 12×20px padding, `--radius`.
- Primary: accent fill, on-accent text. Hover: accent-hover fill. One per view at most.
- Secondary: transparent, accent text, border-strong outline. Hover: accent outline.
- Quiet: a plain link.
- Focus (all interactive elements): 2px accent outline, 2px offset. Disabled: 50% opacity, no pointer.

**Links.** Accent color, underlined in running text. In lists of titles the underline appears on
hover only. Visited links keep the accent color.

**Eyebrow.** Caption-size uppercase accent label above a heading. Used sparingly: the homepage
hero and the back-link on detail pages.

**Research area.** Sans 600 title and one or two sentences, marked by a 2px accent rule on the
left. No card, no icon.

**Publication entry.** Figure thumbnail in a fixed 3:2 box on the left (above the text on phones);
serif title linking to the article; authors in small muted text with the lab member's name in
bold; journal in italic accent with the year; the summary behind a "Summary" disclosure. Entries
are grouped under year headings and separated by hairlines. Markup: `_includes/publication-entry.html`.
On the Publications page each entry also carries its number (newest highest) in serif 600 at
title size, muted, in its own column at the left edge, level with the year heading.

**Course and talk entry.** Serif title, one muted meta line (type, venue, date), then the
description at prose width.

**Person.** Name in sans 600, degree and institution in muted text, project on its own line.
Square photo with `--radius` when there is one. A section with nobody in it is not shown.
Markup: `_includes/person.html`.

**Definition rows.** Term on the left, explanation on the right, hairlines between rows (the
methods list on the homepage).

**Figure.** Image on `--color-figure`, 1px border, `--radius`, optional small muted caption.
A figure that is transparent outside its own panels uses `figure--bare`: no backing, border or
radius, so the page shows through in both themes.

**Profile icons.** One row of icon links under the hero buttons: email and the academic
profiles. 22px inline SVG in a 44px target, muted, accent on hover, each with an `aria-label`.
Markup: `_includes/profile-icons.html`. The footer keeps the same links as text.

**Footer.** Sunken band: lab name and department on the left, contact and profile links on the
right, copyright and sitemap on a last line. All footer text uses `--color-muted` or stronger.

**Logo chip.** A logo on `--color-figure` with a 1px border and `--radius`, 32 to 72px tall.

## Imagery and icons

- Images are the lab's own scientific figures and the PI's portrait. No stock photos or
  decorative illustration.
- Software and institution logos appear once each, small, as logo chips. They never fill a
  section or sit directly on the page background.
- Icons: the menu and theme toggle, and the profile icons in the hero. All inline SVG; there
  are no icon fonts. Icons never decorate headings, cards or lists.
- Large figures are exported as WebP at about 2× display width (see WEBSITE_MASTER.md §4.1).

## Not allowed

Gradients, glass effects, drop shadows on content, centered body text, justified text, emoji as
icons, more than one accent color, cards with identical icon-title-text triplets, fade-in
animations on page load.
