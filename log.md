# Website Change Log

All changes to the Alherz Lab website are recorded here in reverse chronological order.

---

## 2026-12-12 (Home link in the navigation)

Requested by Aziz: not every visitor thinks to click "Alherz Lab" to get back to the homepage.

### Navigation
- `_data/navigation.yml`: new first entry, "Home" → `/`, before Publications. The navigation is now Home, Publications, Group, Teaching, Talks, CV. No template or style change: `_includes/masthead.html` already builds the links from this file and marks the current page, so Home gets the accent underline on the homepage only.
- The site name "Alherz Lab" still links to the homepage as well.

### Verification
- Local preview: Home is first on every page checked (Home, Publications, CV, Sitemap, 404, a publication page). It is marked current on the homepage only; a publication page still marks Publications.
- Fit: the six links stay on one row from 768px up (102px left between the site name and the first link at 768px, the tightest width). Below 768px they sit behind the Menu button, Home first, each row 52px tall. No horizontal scroll at 320, 375, 767, 768, 820, 1024 or 1440px.

### Housekeeping
- `DESIGN.md` (Header), `WEBSITE_MASTER.md` §2 and §10, and `WEBSITE_DASHBOARD.html` (changelog) updated.

---

## 2026-12-12 (molecular dynamics added to the methods)

Requested by Aziz: add molecular dynamics to the lab's methods, especially in "Computation-Driven Discovery". All in `_pages/about.md`.

### Copy
- **Computation-Driven Discovery**: new second row in the methods list, between DFT and Microkinetic Models: "Molecular Dynamics: Molecular dynamics (MD) simulations then follow these systems in motion at finite temperature, capturing how ions and molecules move through materials and across surfaces, behavior that static calculations miss." The list now reads DFT → molecular dynamics → microkinetic models → machine learning.
- Same section, Microkinetic Models row: "These quantum-mechanical insights…" → "These atomic-scale insights…", because the row now follows both DFT and MD.
- Hero sentence and the page `description`: "We use DFT, microkinetic modeling, and machine learning…" → "We use DFT, molecular dynamics, microkinetic modeling, and machine learning…".
- Not changed in this step: the software logo row (no MD code named). The CV's Skills list was updated afterwards, see below.

### Verification
- Local preview: four rows in the methods list at 375, 768 and 1440px, no horizontal scroll. The hero sentence is one line longer (3 lines at 1440px, 5 on a phone).

### CV (follow-up, requested by Aziz)
- `_pages/cv.md`, Skills → Computational Chemistry: added "Molecular Dynamics (MD)" after "Density Functional Theory (DFT)", the same order as the homepage methods list. Checked in the built CV page.

---

## 2026-12-12 (profile icons, publication numbers, homepage wording)

Seven changes requested by Aziz after the overhaul.

### New Content
- **Profile icons in the hero** (`_includes/profile-icons.html`, new; included in `_pages/about.md` under the two buttons): Email, Google Scholar, ORCID, Scopus, GitHub, LinkedIn as inline SVG icons (24×24 grid, Simple Icons shapes for the five brands, a plain envelope for email). Links come from `author` in `_config.yml`, the same values the footer uses. Each link has an `aria-label` and a `title`. Styles: `.icon-links` in `_sass/layout/_site.scss` (44px targets around 22px icons, muted color, accent on hover).
- **Collaborator**: Prof. Momo Safari, "Hasselt University | IUMAT", linked to his Hasselt University page, added as the fifth entry of the Collaborations list in `_pages/about.md`.

### Publications numbering
- `_pages/publications.html`: removed the "26 peer-reviewed journal articles." sentence (the Google Scholar sentence stays). Each entry now shows its number, newest = highest, oldest = 1, computed from the collection (`pubs.size | minus: forloop.index0`), so a new publication renumbers nothing by hand.
- The list order is now `site.publications | reverse` (date, then file name) instead of `sort: "date" | reverse`. Why: Liquid's `sort` gives no fixed order to articles that share a date, and the CV uses the collection order, so the two pages could have numbered the same article differently. Effect: within 2018 and within 2022, three articles each changed places (their `date` is the same placeholder, `YYYY-01-01`); they now follow the file numbers (`2022-003`, `-002`, `-001`). Give those files real dates if the true order differs.
- `_includes/publication-entry.html`: optional `number` parameter adds `<span class="pub__num">` and the class `pub--numbered`. The homepage's three recent publications pass no number and are unchanged.
- `_sass/layout/_site.scss`: `.pub--numbered` gives the number its own column at the left edge, level with the year heading; the graphic and text move right (24px column plus the gap). Same on phones, where the graphic and text stack beside the number. `.pub__num`: serif 600, 20px, muted, right-aligned.
- `_pages/cv.md`: the Publications list is now `<ol reversed>`, so the browser numbers it from the count down to 1 with no number written in the file.

### Fixes
- **Research figure in dark mode** (`ResearchAreas.webp` on the homepage): the image is already transparent between its three panels; the white came from the white backing every figure gets. New modifier `.figure--bare` (no backing, border or radius) on that figure, so the page shows between the panels in both themes. The image file is unchanged.
- `_pages/about.md`: "All 26 publications" link under Recent Publications now reads "All publications".

### Copy (less hydrogen storage, more battery energy storage)
- Hero sentence and the page `description`: "…CO₂ reduction, hydrogen storage, and clean energy" → "…CO₂ reduction, energy storage, and clean energy".
- Research area "Energy Storage & Conversion": now "Computationally screening and designing novel materials for advanced battery technologies, including their ionic transport and charge-discharge behavior, as well as materials for hydrogen (H₂) storage."
- "Engineering a Sustainable Energy Future", third paragraph: last sentence now "Our work in this area focuses on next-generation battery materials: we model ionic transport and the charge-discharge process to guide their design." (hydrogen storage no longer mentioned there).
- Hydrogen storage is now mentioned once on the homepage (the research area), down from three times. The battery wording reuses terms already on the page ("ionic transport", "charge-discharge process").

### Verification
- Production build succeeds. Publications page: 26 entries numbered 26 to 1 in strict order; CV: 26 items in the reversed list; every number points to the same article on both pages (compared by article link).
- Local preview at 375, 768 and 1440px: no horizontal scroll on Home, Publications or CV. Icons checked enlarged (all six shapes correct), one row on phones, first icon lined up with the text. Keyboard: Tab reaches each icon with the focus ring. Contrast: icons and numbers 5.93:1 light, 7.67:1 dark; every text node on the three pages passes in both themes.
- Dark mode: the three figure panels sit directly on the page background.

### Housekeeping
- `DESIGN.md`: new components "Profile icons" and the numbered publication entry; "Figure" gains the bare variant; the icons rule now allows the profile icons.
- `WEBSITE_MASTER.md` §2, §3.1, §3.2, §3.3, §10 and `WEBSITE_DASHBOARD.html` (changelog) updated.

---

## 2026-12-12 (template cleanup)

Removed, at Aziz's request, the template pages and theme files that nothing uses after the overhaul. All were tracked in git, so they can be restored from commit `d40a337`.

### Removed
- **Template pages** (`_pages/`): `archive-layout-with-content.md`, `category-archive.html`, `collection-archive.html`, `cv-json.md`, `markdown.md`, `non-menu-page.md`, `page-archive.html`, `portfolio.html`, `tag-archive.html`, `terms.md`, `year-archive.html`, `workshops.html` (listed a `workshops` collection that does not exist). Their URLs (`/markdown/`, `/terms/`, `/cv-json/`, `/tags/`, `/categories/`, `/year-archive/`, `/portfolio/`, `/Workshops/`, `/nmp/`, `/md/`, `/resume-json` and the others) now return the 404 page.
- **Placeholder content and data**: `_posts/2012-08-14-blog-post-1.md`, `_drafts/post-draft.md`, `_data/cv.json` (sample "GitHub University" CV), `_data/comments/` (sample comments), `scripts/cv_markdown_to_json.py`, `scripts/update_cv_json.sh` (only served the JSON CV page).
- **Includes no layout or page references**: `author-profile.html`, `sidebar.html`, `social-share.html`, `post_pagination.html`, `page__taxonomy.html`, `page__hero.html`, `breadcrumbs.html`, `category-list.html`, `tag-list.html`, `comment.html`, `comments.html`, `comments-providers/`, `cv-template.html`, `read-time.html`, `paginator.html`, `toc`, `gallery`, `feature_row`, `group-by-array`, `nav_list`.
- **Unused layouts**: `archive-taxonomy.html`, `cv-layout.html`, `splash.html`.
- **Old scripts**: `assets/js/main.min.js`, `_main.js`, `theme.js`, `collapse.js`, `plugins/`; `assets/css/collapse.css`; `package.json` (it only built the old bundle).
- **Style partials**: `_sass/layout/_masthead.scss`, `_footer.scss`, `_sidebar.scss`, `_navigation.scss`, `_json_cv.scss`, `_sass/theme/_air_light.scss`, `_air_dark.scss`. `assets/css/main.scss` no longer imports `layout/navigation`, `layout/json_cv` or Font Awesome.
- **Icon fonts**: `_sass/vendor/font-awesome/`, `assets/webfonts/` (Font Awesome), `assets/css/academicons*.css`, `assets/fonts/academicons.*`, and the Academicons `<link>` in `_includes/head/custom.html`. No built page used an icon class. `_sass/_syntax.scss`: removed the code-block corner icon that needed Font Awesome.

### Housekeeping
- `_config.yml`: removed the empty `portfolio` collection and its defaults, and the `exclude:` lines for the deleted `assets/js/_main.js`, `assets/js/plugins`, `package.json*`.
- `_pages/sitemap.md`: removed the empty "Posts" section.

### Talk map removed (Aziz's decision, after the re-check)
- Removed `_pages/talkmap.html`, `talkmap/` (map page, Leaflet files, `org-locations.js`), `talkmap.py`, `talkmap.ipynb`, `talkmap_out.ipynb` and `.github/workflows/scrape_talks.yml`. Why: the map plotted the template's four sample talks (London, Berkeley, Los Angeles, San Francisco), not the two real talks; the page text was template text; and the 850px map overflowed on phones and tablets. The page was public (Sitemap page and `sitemap.xml`) although not linked from Talks.
- The workflow re-ran the notebook on every push touching `_talks/` and committed with `git add .`. It stops running once this change is pushed; until then it still exists on GitHub.
- `_pages/talks.html`: removed the `{% if site.talkmap_link == true %}` link block. `_config.yml`: removed `talkmap_link`.
- `/talkmap.html` and `/talkmap/map.html` now return the 404 page. `sitemap.xml` went from 41 to 39 URLs.

### Kept on purpose
- `markdown_generator/`, Docker files, `README.md`, `CONTRIBUTING.md`, `LICENSE`.
- `_sass/layout/_buttons.scss`, `_forms.scss`, `_notices.scss`, `_tables.scss`, `_syntax.scss` and the susy/breakpoint vendor folders: still imported (forms extends `.btn`).
- Template images in `images/` (`500x300.png`, `bio-photo*.jpg`, `editing-talk.png`, `profile.png`, `themes/`).

### Verification
- Production build (`JEKYLL_ENV=production`) succeeds; 18 HTML pages plus the publication pages are built; no built page references the removed scripts or icon fonts. `main.css` 157 KB → 46 KB (34 KB → 9.5 KB gzipped).
- Browser re-check after the removals (local preview): Home, Publications, Group, Teaching, Talks, CV, Sitemap, 404, one publication, one course and one talk page all load with no failed requests and one H1 each. No horizontal scroll at 375, 768 or 1440px on any of them. Every text node on those 11 pages meets contrast in both themes (lowest 5.48:1 light, 7.67:1 dark). Phone menu, theme toggle and the publication "Summary" toggle work.

### Follow-up fixes found during the re-check
- `_pages/sitemap.md`: the page listed nine blank rows (untitled files such as redirects, `feed.xml`, `main.css`) and a "Page Not Found" row. It now starts with a Home link, skips untitled files and the 404 page, and capitalizes the collection headings (Publications, Talks, Teaching). Removed the unused `author_profile: true`.
- `DESIGN.md`: the icons rule and the `--global-*` note no longer mention template pages or icon fonts.
- After the talk map removal: production build succeeds (121 files); no built file mentions the talk map; Talks and Sitemap pages render with no horizontal scroll at 375, 768 and 1440px.
- `WEBSITE_MASTER.md` (§2, §3.5, §3.6, §4.2–4.4, §5.3–5.5, §6.2, §6.5, §9, §10) and `WEBSITE_DASHBOARD.html` (page list, known issues, tech cards, changelog) updated to match. §3.5 now has the real details of the SBMR talk.

---

## 2026-12-12 (stylistic overhaul)

Full restyle of the site to a written design system. Direction "Journal", chosen by Aziz from three rendered samples: serif headings over a sans body, warm paper background, one teal accent, hairlines instead of boxes. Also chosen: left-aligned text, self-hosted fonts, header name "Alherz Lab". Nothing committed yet at the time of writing. The pre-overhaul state is commit `d40a337` and the backup `AlherzLabWebsite/20261212_backup/`.

### Design system
- **New `DESIGN.md`** (repo root, added to `exclude:` in `_config.yml` so it is not published): color roles for light and dark with measured contrast, type scale, spacing scale, shape, components, imagery rules. Every later visual change should follow it.
- **New `_sass/_tokens.scss`**: `@font-face` rules and the CSS custom properties for fonts, type sizes, spacing, widths and radius.
- **Colors** (`_sass/theme/_default_light.scss`, `_default_dark.scss`): the `:root` and `html[data-theme="dark"]` blocks now define `--color-*` tokens (light: bg `#fbfaf7`, text `#1b1f24`, muted `#5a626b`, accent `#17647c`; dark: bg `#14181c`, text `#e8e6e1`, muted `#a3abb3`, accent `#6cc3da`). The theme's `--global-*` variables are mapped onto them, so old template pages follow too. Removed the dark file's unused `$background`/`$text`/`$link` variables.
- **Fonts**: `assets/fonts/source-serif-4.woff2` (600), `source-sans-3.woff2` and `source-sans-3-italic.woff2` (variable 400 to 600). Subsets downloaded from Google Fonts (SIL OFL) with the `text=` option so they include Greek, sub/superscripts (₂, ²), Δ, ±, − and arrows; 172 KB in total. `_sass/_themes.scss`: `$serif`, `$sans-serif`, `$monospace` stacks updated, headings now use the serif, captions the sans.

### Style
- **`_sass/layout/_site.scss` (new, imported last in `assets/css/main.scss`)**: all components the pages use: container, skip link, header, phone menu, footer, buttons, eyebrow, link list, figure, logo chip, hero, sections, research areas, definition rows, publication entries, people, inner-page layout.
- **`assets/css/main.scss`**: imports `tokens` and `layout/site`; no longer imports `layout/masthead`, `layout/footer`, `layout/sidebar`. Removed the custom rules at the end (site-wide `text-align: justify` and `.archive__item-toc`), so text is left-aligned.
- **`_sass/layout/_base.scss`**: body is a flex column (footer sits at the bottom without the old absolute positioning and script); body 17px/1.6; headings weight 600 with the new sizes; links get color, hover and a 1px underline; one `:focus-visible` ring (2px accent, 2px offset) for every interactive element. Removed the `intro` fade-in keyframes and the global 0.2s transition on text elements (pages no longer start invisible).
- **`_sass/layout/_reset.scss`**: root font size 100% at every width (was 16px, 18px from 768px); removed the old link focus/outline rules.
- **`_sass/layout/_page.scss`, `_archive.scss`, `_navigation.scss`**: removed the float grid that made room for the sidebar, the fade-in animations, the rule under every `h2`, forced link underlines and the image hover shadow.

### Layout and templates
- **Header** (`_includes/masthead.html`, rewritten): "Alherz Lab" wordmark, nav links, theme toggle as a real `<button>` with inline SVG icons, and below 768px a `<button>` labelled "Menu" with `aria-expanded`/`aria-controls` (fixes the unlabeled menu button). Adds a "Skip to content" link. The current section is marked with `aria-current`, also on publication, course and talk detail pages.
- **Footer** (`_includes/footer.html`, rewritten): lab name and department, links to Email, Google Scholar, ORCID, Scopus, GitHub, LinkedIn (from `author:` in `_config.yml`), copyright and Sitemap. Text is 5.5:1 or better on the footer background (was 1.63:1). Removed "Powered by Jekyll & AcademicPages", "FOLLOW: GITHUB FEED" and "Site last updated".
- **`_includes/footer/custom.html` deleted**: it loaded polyfill.io, MathJax, Plotly and Mermaid on every page (about 1.25 MB). No real page used them; only the template demo page `_pages/markdown.md` did.
- **Scripts**: new `assets/js/site.js` (900 bytes, no dependencies) handles the theme toggle and the phone menu; `_includes/scripts.html` loads it instead of `main.min.js`. `_includes/head.html` applies the saved or system theme before first paint and preloads the two main fonts. `assets/js/main.min.js`, `_main.js`, `theme.js` and `plugins/` are no longer loaded but were left in the repo.
- **Layouts**: `_layouts/default.html` (new footer include), `single.html`, `talk.html`, `archive.html`, `archive-taxonomy.html` rewritten as a single column with `<main id="main">`; the sidebar include is gone from all of them. New `_layouts/home.html` for the homepage. `cv-layout.html` (unused) updated to the new footer include. Dropped from `single.html`/`talk.html`: share buttons, previous/next pager, taxonomy footer, comments, related posts.
- **`_config.yml`**: `title` "Aziz Alherz" → "Alherz Lab" (browser tabs now read e.g. "Publications - Alherz Lab"); `DESIGN.md` added to `exclude:`.

### Pages
- **Homepage** (`_pages/about.md`, `layout: home`): rebuilt without inline styles. Hero (department eyebrow, H1, summary, "Aziz Alherz, Assistant Professor", Publications and Join the lab buttons, portrait); Research Areas as a two-column grid plus figure; Engineering a Sustainable Energy Future as text beside the figure; Computation-Driven Discovery as three definition rows with the four software logos as small chips; new Recent Publications (latest three, automatic); Collaborations beside Education (moved down from the top; KU and CU Boulder logos as small chips on white, so they stay readable in dark mode); Join Our Team with an "Email Dr. Alherz" button.
  - Copy kept as written, except: "My research is focused" → "Our research is focused"; CO2/H2 → CO₂/H₂ in the research areas; bold removed from the three method names (they are now the row labels). Images got `width`/`height`, lazy loading and descriptive alt text.
- **Publications** (`_pages/publications.html`, new `_includes/publication-entry.html`): entries sorted by date under year headings with jump links; each entry has the TOC graphic in a fixed 3:2 box, the title linking to the article (`paperurl`), authors taken from the start of `citation` with "Alherz, A. W." / "Alherz, A." in bold, journal and year, and the excerpt behind a "Summary" toggle. The repeated "Recommended citation" and "Link to Article" lines are gone from the list. Page height at 375px: 15,394px → 12,334px; at 768px: 12,094px → 7,021px.
- **Publication detail pages** (`_layouts/single.html`): now show the TOC graphic, the excerpt, the citation and a "Read the article" button.
- **Group** (`_pages/group.md`, new `_includes/person.html`): added a Principal Investigator entry; members in a two-column grid; a role with no members is no longer shown (removes "No current postdoctoral researchers" and "No alumni yet"); the postdoc invitation moved into the Join the Lab paragraph. Inline styles removed.
- **Teaching, Talks** (`_includes/archive-single.html`, `archive-single-talk.html`): simpler entries (title, one meta line, description) at reading width.
- **CV** (`_pages/cv.md`, `_includes/archive-single-cv.html`, `archive-single-talk-cv.html`): section headings are now `h2` (were `h1`); publications listed as citation plus an "Article" link; talks and courses as one line each; fixed invalid list markup.
- **404** (`_pages/404.md`): added a "Go to the homepage" button.

### Verification
- Local Jekyll build (development) and a production build (`JEKYLL_ENV=production`, compressed HTML) both succeed. The production build showed that `//` comments inside inline scripts break once the HTML is compressed onto one line, so the head script uses a `/* */` comment.
- Checked in the browser at 375, 768 and 1440px, light and dark: no sideways scroll on Home or Publications; fonts load (Source Serif 4 600, Source Sans 3 400–600 normal and italic); phone menu opens and closes and sets `aria-expanded`; theme toggle switches and is remembered; Tab reaches the skip link first and every focused element shows the ring.
- Contrast measured in the browser. Light: body 15.9, muted text 5.9, links and accent 6.4, footer text 5.5, footer links 5.9, primary button 6.7. Dark: body 14.3, muted 7.7, links 8.9, footer text 8.0, primary button 9.4.
- Homepage heading outline: H1, then H2 sections with H3 inside. All images have alt text.
- Homepage transfer: about 2.7 MB → about 1.4 MB with everything loaded, about 0.4 MB before scrolling (figures and logos below the fold load lazily).

### Known, not changed
- Template leftovers still in the repo and still built: demo pages (`markdown.md`, `terms.md`, `cv-json.md`, `non-menu-page.md`, archive pages, portfolio, workshops), the 2012 placeholder blog post, and theme files no longer used by any layout (listed in `WEBSITE_MASTER.md` §9). Font Awesome and Academicons stay in the stylesheet (157 KB, 34 KB gzipped) only because those demo pages use them.
- `_publications/2025-001.md`: the citation shortens the author list with "et al." before Alherz, so no name is bolded on that entry.
- No social preview image (`og_image`) yet.
- Copy was not edited beyond the three small changes listed above.
- The two items under "Known, not changed" in the entry below no longer apply: the invalid hover color and the menu button's missing focus outline were both replaced by the new styles.

### Housekeeping
- `WEBSITE_MASTER.md` updated (§1, §2 incl. the missing Group page, §3.1–3.3, §4.2–4.4, §5.4, §6.1, §8, §9, §10) and `WEBSITE_DASHBOARD.html` (Group row, technology cards, changelog).
- `.claude/launch.json`: a temporary `design-directions` preview entry was added for the three samples and removed again.

---

## 2026-12-12

### Backup
- Full copy of the site folder (including `.git`) made before the fixes below: `AlherzLabWebsite/20261212_backup/` (sibling of `AzizAlherz.io`, so it is not deployed). Checked identical with `diff -rq`. Note: its `.git/config` holds the same remote URL as the live folder.

### Fixes (web review "Must fix" items)
- **Homepage opening says what the lab does** (`_pages/about.md`): replaced the "Department of Chemical Engineering / Assistant Professor" header with an `<h1>` "Alherz Lab", a one-sentence research summary (same wording as the page's meta description), and a line "Assistant Professor · Department of Chemical Engineering · Kuwait University". KU logo shrunk from max-height 200px to 120px; its alt text changed from "KU Logo" to "Kuwait University Department of Chemical Engineering". On a 375px phone the summary now ends ~340px from the top (was below two screens of scrolling).
- **Real section headings** (`_pages/about.md`): the six section titles (Education … Join Our Team!) were `<span>`s styled to look like headings; now `<h2>` with the same inline size/centering (`border-bottom:none; padding-bottom:0` cancels the theme's h2 underline). The page previously had no H1/H2.
- **Homepage image weight ~8.4 MB → ~215 KB**: new resized WebP copies `images/MNCs-TOC.webp` (1540×861, 132 KB; was 5.1 MB PNG 2904×1622), `images/ResearchAreas.webp` (1540×477, 62 KB; was 1.4 MB PNG 4326×1338), `images/PersonalImage.webp` (400×414, 17 KB; was 1.85 MB PNG 1549×1600). Made with `cwebp -q 85 -alpha_q 100 -resize`; transparency kept. `about.md` and `_config.yml` (`author.avatar`) now point to the WebP files. The original PNGs are left in `images/` unchanged.
- **Link contrast** (WCAG AA needs 4.5:1):
  - `_sass/theme/_default_light.scss`: `--global-link-color` #52adc8 → #1a6f8a (2.6:1 → 5.7:1 on white); `--global-link-color-visited` → #2a7284 (5.5:1).
  - `_sass/theme/_default_dark.scss`: `$link` #0ea1c5 → #5cc8e6 (3.1:1 → 4.8:1 on #474747); `$link-dark` (hover) now mixes toward white instead of black so hover text stays readable (6.3:1).
- **Theme toggle reachable by keyboard** (`_includes/masthead.html`): the `<a role="button">` had no `href` (skipped by Tab) and its label pointed at an `aria-hidden` icon. Added `href="#"` and `aria-label="Toggle light and dark theme"`, plus a short inline script that cancels the `#` jump and lets Space activate it. Kept as a link rather than a `<button>` because `jquery.greedy-navigation.js` selects every `#site-nav button` as the phone-menu button.

### Verification
- Built locally with Jekyll 3.10 (github-pages 233) and checked at 375/768/1440px, light and dark: no sideways scroll; phone menu opens; headings H1 + 6×H2; link contrast measured in the browser (5.70 light, 4.80 dark); Tab reaches the toggle, Enter and Space both switch the theme without scrolling.
- Local build setup: gems in `vendor/bundle` (git-ignored). Ruby 3.4.1 here has no C++ compiler configured, so eventmachine needed `MAKEFLAGS="CXX=<wrapper calling xcrun clang++ -isysroot $(xcrun --show-sdk-path) -I$SDK/usr/include/c++/v1>"`.

### Known, not changed
- `_default_light.scss` `--global-link-color-hover: mix(#000, #2f7f93, 25%)` is emitted literally (Sass does not evaluate functions inside custom properties), so that hover color is invalid in browsers. Pre-existing.
- The hamburger button has `outline: none` (`_sass/layout/_navigation.scss`), so its keyboard focus is invisible. Pre-existing.

### New Content
- **New publication:** Added `_publications/2026-006.md` — "On the Mechanism of Catalytic Chain Transfer Photopolymerization (CCTP²): the Good, the Bad, and the Ugly," *ACS Catalysis*, published online December 5, 2026 (Crossref `published-online`). DOI: https://doi.org/10.1021/acscatal.6c08369. Authors: Bagnall, N. R., Jones, M. H., Kosak, T. M., Donovan, B. R., Alherz, A. W., & Worrell, B. T. (Alherz and Worrell corresponding). Excerpt summarized from the abstract. No volume/pages yet (ASAP). The superscript in "CCTP²" is the Unicode ² character so it renders in page titles and meta tags.
- **TOC graphic:** `new_items/TOC_cs-2026-08369u_0013.png` (834×453, also copied to `toc_figures/`) → `images/toc/2026-006.png` (520×282), scaled with `sips`.

### Housekeeping
- Updated `WEBSITE_MASTER.md` (§2, §3.2 table and count, §4 image note, §10 changelog, last-updated date) and `WEBSITE_DASHBOARD.html` (publication count, TOC count, changelog) to 26 publications.

---

## 2026-11-18

### New Content
- **New publication:** Added `_publications/2026-004.md` — "Sparse Binary Matrix Representation-Based CNN for UV/Vis Optical Property Prediction," *Journal of Engineering Research*, November 2026. DOI: https://doi.org/10.1016/j.jer.2026.10.071. Authors: Alhajeri, M. S., & Alherz, A. W. Crossref gives only the issue month (2026-11), so `date: 2026-11-03` is the Crossref record-creation date. No abstract is available from Crossref, so the excerpt is a one-line summary based on the title.
- **New publication:** Added `_publications/2026-005.md` — "Potential-Dependent Hydricities and Bond Dissociation Free Energies of Metal Surface Hydrides," *ACS Applied Materials & Interfaces*, published online November 12, 2026. DOI: https://doi.org/10.1021/acsami.6c12761. Authors: Alherz, A. W., & Alsunni, Y. A. Excerpt summarized from the abstract. No volume/pages yet (ASAP).
- **TOC graphics:** `toc_figures/JER_10.1016j.jer.2026.10.071.png` (4587×1883) → `images/toc/2026-004.png` (520×213); `toc_figures/am-2026-12761w_0010.png` (1000×533) → `images/toc/2026-005.png` (520×277). Both scaled to 520 px wide with Lanczos; transparency kept (the CSS adds a white background).

### Fixes
- **Publication years corrected to the journal-issue year** (checked against Crossref while compiling `docs/CV_info.md`; the site had the online-first year):
  - `_publications/2018-002.md` (JACS, "Benzimidazoles as Metal-Free and Recyclable Hydrides…", 141(1), 272–280): `date` 2018-01-01 → 2019-01-09; citation year (2018) → (2019).
  - `_publications/2024-002.md` (ACS Electrochemistry, "Prediction of Potential-Dependent Kinetics… Ti@4N-Gr", 1(3), 328–337): `date` 2024-01-01 → 2025-03-06; citation year (2024) → (2025).
  - Filenames, `permalink`s and `tocimage` paths left unchanged so existing links keep working. Both papers now sort under their new years on the publications and CV pages.
  - `WEBSITE_MASTER.md` §3.2 table rows moved to 2019 / 2025 and §10 changelog entry added; `WEBSITE_DASHBOARD.html` changelog updated.

### Housekeeping
- Updated `WEBSITE_MASTER.md` (§2, §3.2 table and count, §4 image note, §10 changelog) and `WEBSITE_DASHBOARD.html` (publication count, TOC count, changelog) to 25 publications.

### New Group Members
- **New graduate students:** Added `_team/hanin-abdelgalil.md` (Ph.D. Chemical Engineering), `_team/lynn-saleh.md` (M.S. Chemical Engineering) and `_team/farah-alrabiah.md` (M.S. Chemical Engineering), all `role: graduate`, Kuwait University. `project` is left blank until research topics are decided.
- **`_pages/group.md`:** In the Graduate Students section, the "Project:" line now renders only when `project` is set, so members without a topic don't show an empty "Project:" label. Undergraduate and postdoc sections unchanged.

---

## 2026-10-28

### New Content
- **TOC graphics on the publications page:** Added `images/toc/` with one TOC / graphical-abstract image for each of the 23 publications, named after its `_publications/` file (e.g. `2018-001.png`). Source files were downloaded by hand from the publisher article pages into `Alherz_Website/toc_figures/` (left untouched). All are copied byte-for-byte except `2018-001.png` (Chem Soc Rev, `c7cs00171a-ga.png`), which was scaled from 1536×945 (1.25 MB) to 520×320 (156 KB) to match the other images' 520 px width. Source → target: `c7cs00171a-ga.png`→2018-001, `m_ja8b09653_0009.png`→2018-002, `m_jp8b08536_0008.png`→2018-003, `m_jp7b12093_0017.png`→2018-004, `m_c9cc00928k-ga.png`→2019-001, `m_cs9b04773_0008.png`→2020-001, `m_c9dt04691g-ga.png`→2020-002, `m_ja1c03428_0008.png`→2021-001, `m_jp1c07484_0001.png`→2021-002, `m_jz0c03662_0005.png`→2021-003, `m_d1cp02193a-ga.png`→2021-004, `m_cs2c01832_0001.png`→2022-001, `m_d2ya00114d-ga.png`→2022-002, `Predictive energetic tuning of C-Nucleophiles ….jpg`→2022-003, `m_cs3c01978_0008.png`→2023-001, `m_jp4c06826_0011.png`→2024-001, `m_ec4c00073_0008.png`→2024-002, `m_d5ta01163a-ga.png`→2025-001, `m_ao5c06914_0010.png`→2025-002, `m_tz5c00857_0006.png`→2025-003, `m_ef5c05539_0010.png`→2026-001, `ejic70274-blkfxd-0001-m.jpg`→2026-002, `m_ie6c01601_0009.png`→2026-003.
- **Front matter:** Added `tocimage: 'toc/<id>.<ext>'` (path relative to `/images/`) to every file in `_publications/`.
- **`_includes/archive-single.html`:** For publications with a `tocimage`, renders an `<img class="archive__item-toc">` (lazy-loaded, alt text "TOC graphic for <title>") under the title and adds an `archive__item--toc` modifier class to the `<article>`. Other collections (talks, teaching) are unaffected.
- **`assets/css/main.scss`:** Added `.archive__item-toc` styles: floats right at 40% width (max 400px) from the `$medium` breakpoint (768px) up, and stacks full-width above the text on smaller screens. It has a white background so the transparent RSC graphics stay readable in dark mode. `.archive__item--toc` uses the theme's `clearfix` mixin so tall figures don't spill into the next entry.
- To add a TOC graphic for a future paper: save it as `images/toc/<pub-file-id>.<ext>` and add `tocimage: 'toc/<pub-file-id>.<ext>'` to its front matter.

---

## 2026-08-18

### New Content
- **New publication:** Added `_publications/2026-003.md` — "Molecular Property Prediction via Sparse Binary Matrix Representation and Convolutional Neural Networks," *Industrial & Engineering Chemistry Research*, published online August 15, 2026. DOI: https://doi.org/10.1021/acs.iecr.6c01601. Authors: Alherz, A. W., Tezak, C. R., & Alhajeri, M. S.

### Fixes
- **Talk title (`_talks/2025-SBMR.md`):** Changed title from placeholder "SBMR Model for something something" to "SBMR Model for HOMO and LUMO Energy Predictions."
- **Talk description (`_talks/2025-SBMR.md`):** Superscripted the −1 exponent in "kcal mol−1" using `<sup>` tag.

---

## 2026-07-17 (update 10)

### Style
- Restored `text-align: justify` for `p`, `li`, `.page__content`. Author sidebar name/bio left at original left-aligned defaults.

---

## 2026-07-17 (update 9)

### Reverted
- Removed all text-align changes from `assets/css/main.scss`: reverted justified text and author name/bio centering. Site is back to original left-aligned defaults.

---

## 2026-07-17 (update 8)

### Fixes
- **Author sidebar centering:** Replaced blanket `.author__content { text-align: center }` with a `@media (min-width: 925px)` rule targeting `.author__name` and `.author__bio` directly. On mobile the sidebar is a table-cell layout (avatar left, content right), so blanket centering was pushing the name to the far right of the cell. Now centering only applies on desktop where the sidebar is a full-width block.

---

## 2026-07-17 (update 7)

### Style
- **Centered author sidebar:** Added `text-align: center` to `.author__content` in `assets/css/main.scss` so the name and bio are centered under the profile photo.

---

## 2026-07-17 (update 6)

### Style
- **Justified text:** Added `text-align: justify` to `p`, `li`, and `.page__content` in `assets/css/main.scss` for site-wide justified text.

---

## 2026-07-17 (update 5)

### Fixes
- **Mobile image scaling (about.md):** Fixed all fixed-size images on the homepage to be responsive. Changes: KU Logo (`height:200px` → `max-height:200px; max-width:100%`), CU Boulder logo (`height:100px` → `max-height:100px; max-width:100%`), ResearchAreas.png (`width:800px` → `max-width:100%`), software logos flex container (`width:600px` → `max-width:600px; width:100%; flex-wrap:wrap` with `max-width:40%` per logo so they wrap on small screens).

---

## 2026-07-17 (update 4)

### New Content
- **Replaced CarbonCycle image:** Swapped `images/CarbonCycle.jpeg` for `images/MNCs-TOC.png` in `_pages/about.md`. Fixed inline style from fixed `height:800px` to `max-width:100%; height:auto` for proper mobile scaling.

---

## 2026-07-17 (update 3)

### Analytics
- **GA4 Measurement ID added:** Set `tracking_id: "G-WT34ZS286N"` in `_config.yml` (stream: Alherz Lab Website, URL: https://azizalherz.github.io).

---

## 2026-07-17 (update 2)

### New Content
- **_team/ collection:** Added `_config.yml` entry for `team` collection (`output: false`).
- **Team files:** Created `_team/ali-albather.md` (grad, project: Systematic Improvement of NECs as Liquid Organic Hydrogen Carriers) and `_team/aseel-malallah.md` (undergrad, project: Exploring Potential Applications of Quinones and Thioquinones in Electrochemistry).
- **Group page refactor:** Rewrote `_pages/group.md` to loop over `site.team` filtered by `role` field (graduate / undergraduate / postdoc / alumni). Adding or graduating a member now only requires editing their individual file. Alumni section supports `current_position` field for future use.

---

## 2026-07-17

### Fixes
- **Fix #1 — Removed placeholder files:** Deleted `_portfolio/portfolio-1.md`, `_portfolio/portfolio-2.html`, `_workshops/workshop-1.html`, `_workshops/workshop-1.md` (template placeholders with no real content).
- **Fix #2 — Author name:** Uncommented `name: "Aziz Alherz"` in `_config.yml` so the name appears in the sidebar.
- **Fix #2 — LinkedIn URL:** Changed `linkedin` value in `_config.yml` from full URL to username-only (`alherzaziz`) to match the template's auto-prefix behavior.
- **Fix #2 — Analytics:** Enabled `google-analytics-4` provider in `_config.yml`. Tracking ID placeholder set to `G-XXXXXXXXXX` — must be replaced with real GA4 Measurement ID.
- **Fix #3 — Publication URL:** Fixed `paperurl` in `_publications/2025-003.md` — replaced Google search redirect with direct ACS DOI link `https://pubs.acs.org/doi/full/10.1021/acsmaterialslett.5c00857`.

### New Content
- **Group page:** Created `_pages/group.md` with sections for Graduate Students, Undergraduate Students, Postdoctoral Researchers, and Alumni. Added Aseel Malallah (undergrad) and Ali Albather (grad student).
- **Navigation:** Added "Group" link to `_data/navigation.yml`.
- **New publication:** Added `_publications/2026-002.md` — "Temperature-Driven Nickel Phosphide Phase Transformation and Its Impact on Furfural Hydrogenation Catalysis," *European Journal of Inorganic Chemistry*, July 2026.

### SEO
- Added `description:` meta fields to: `_pages/about.md`, `_pages/publications.html`, `_pages/teaching.html`, `_pages/talks.html`, `_pages/cv.md`, `_pages/group.md`.

### Housekeeping
- Created `log.md` (this file) to track all future changes.
- Updated `CLAUDE.md` with rule to update `log.md` on every edit.
