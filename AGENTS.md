# Repository guide

## Purpose and architecture

This repository contains Ruihan Gao's public academic website at `https://ruihangao.github.io/`, based on Jon Barron's website template. It is a hand-edited, single-page static site: HTML, CSS, vanilla JavaScript, and locally hosted images/PDFs. There is no package manager manifest, build step, application framework, backend, templating engine, or automated test suite in this checkout.

Edit the source files directly. Keep routine content changes small and preserve the existing academic-page design. Do not introduce a framework, dependency installation, generated output, or a broad markup rewrite for an ordinary publication or biography update.

## File and folder map

| Path | Role and editing guidance |
| --- | --- |
| `index.html` | The entire page: metadata, introduction, contact links, portrait, selected news, research experience, selected publications, expandable older publications, equal-contribution note, template credit, and analytics. All news, publication, and experience data is written directly into HTML. |
| `stylesheet.css` | Global typography, link colors, custom element styles, legacy image-fade helpers, and the collapsible section. Much of the actual layout also lives in inline styles in `index.html`. |
| `script.js` | Registers click handlers on `.collapsible` buttons. Toggles the button's `.active` class and the immediately following element's inline `display` between `block` and `none`. |
| `data/` | Personal assets: `RuihanGao_CV.pdf`, the full portrait `RuihanGao.jpg`, displayed portrait `RuihanGao_circle.jpg`, active favicon `RuihanGao_icon.jpg`, and alternate `RuihanGao_icon_400px.png`. This is not a structured publication database. |
| `images/` | Publication teasers, usually named `<project>_teaser.<extension>` or `<author><year><topic>_teaser.png`. Contains PNG, JPEG, WebP, SVG, and MP4 assets; preserve exact filename capitalization. |
| `files/` | Locally hosted paper PDFs, usually named `<author><year><topic>.pdf`. Some paper links instead point to arXiv or publisher sites. Git also tracks historical study images under `files/mturk_TD_*`; see the checkout note below. |
| `README.md` | Short site description and attribution to the upstream template. |
| `.gitignore` | Lists `.claude/` and `.vscode/`. The existing `.vscode/settings.json` is already tracked despite this ignore rule. |
| `.vscode/` | Editor configuration, not website code. |
| `.claude/` | Local agent permissions/settings, ignored by Git; not part of the website. |
| `.git/` | Git metadata; do not edit directly. |

macOS `.DS_Store` files and the empty `._stl/` directory observed during review are not site source. Avoid adding filesystem metadata to commits.

Project URLs such as `/Text2TactileGraphics/` and `/TactileDreamFusion/` are linked using full URLs, but their source folders are absent here. Do not assume this repository contains those project websites.

## Page structure and content conventions

The main page is a centered table with nested tables, in this order:

1. **Introduction:** English and Chinese name, biography and research interests, prior experience, and a centered row of Email / CV / Github / Google Scholar / Linkedin links. The biography is on the left and the portrait on the right. Clicking the displayed circular portrait opens the full portrait.
2. **Selected News:** A two-column Date/News table with six initial entries, directly after the biography. Preserve supplied date precision; do not invent months for year-only entries.
3. **Research Experience:** A semantic section with five entries: CMU, Roblox, Meta, A*STAR, and NTU. `.experience-list` is a five-column grid, changing to two columns at 680px and one at 420px. Each entry has a locally hosted organization icon (`.experience-icon`, a 112px-wide by 48px-high frame with `object-fit:contain`; NTU uses an overflow-hidden wrapper to hide only the JPEG's white margins), institution heading, role/dates, and research focus or honors.
4. **Selected Publication:** The main publication list, generally newest first. It currently contains eleven entries, starting with NeuralCarving and Evolving Gaussian Subspace as recent submissions, followed by Text2TactileGraphics through Fast Texture Classification. The two submissions use `<em>In submission</em>` without an arXiv placeholder link: NeuralCarving has only Webpage; Evolving Gaussian Subspace has Webpage / Code / Data and equal-contribution markers for Yuhan Wu and Ruihan Gao. Add paper links only when supplied.
5. **Others:** A collapsible button followed immediately by `<div class="content">`, containing a separate table of six additional publications at the initial review. It starts hidden.
6. **Footer:** Equal-contribution explanation and right-aligned template attribution.
7. **Scripts:** Statcounter configuration and external analytics script/noscript fallback, followed by the local `script.js` near the end of the body.

Each publication is a `<tr>` with two cells:

- Left: a teaser image with `width="100%"`, or the Tactile DreamFusion video using `.publication-video`. Its local `images/gao_tactiledreamfusion2024.mp4` plays with `autoplay muted loop playsinline`; the original teaser remains the poster and unsupported-browser fallback. The video links to the project page.
- Right: `style="padding:20px;width:75%;vertical-align:middle"`; a linked `<papertitle>`, author list, venue/year, slash-separated resource links, and optional short description or award paragraph.

Ruihan Gao's name uses `<strong>` in author lists. Coauthors may have linked homepages. Equal contributors use `<sup>&#42;</sup>` and share the footer explanation. Selected publication venues generally use `<em>`; older entries have some plain-text venue formatting. Publication awards use bold `.award-badge` labels with a pale-gold background (`#fff3cd`) and dark-gold text (`#805500`); news award mentions use plain bold text. Resource labels include `Webpage`, `Paper`, `Code`, `Models`, and `Data`; include only resources actually supplied for the work.

Preserve author order, contribution markers, publication status, venue, year, and existing URLs unless the requested edit changes them. Research descriptions use concise first-person-plural prose. Do not invent biographical details, results, awards, or missing resource URLs.

## Visual style

The design is a compact, white-background academic CV/publication page with black text, blue links, generous space between publication rows, and no navigation bar, cards, shadows, or decorative panels.

| Property | Current implementation |
| --- | --- |
| Main content | `width:100%`, `max-width:800px`, centered using auto margins |
| Tables | Borderless, zero border spacing, `border-collapse:separate` |
| Font | `Lato`, falling back to Verdana, Helvetica, then sans-serif |
| Body and author text | 16px; original line spacing and Lato font retained |
| Name | Custom `<name>` element, 32px |
| Section heading | Custom `<heading>` element or section `<h2>`, 22px |
| Paper title | Custom `<papertitle>` element, 14px, weight 700 |
| Links | `#1772d0`; hover/focus `#f09228`; no underline |
| Introduction | 2.5% cell padding; declared text width 63%, portrait width/max-width 40% |
| Publication text cell | 20px padding and 75% width; teaser occupies the remaining column |
| Others button | Full width, 18px type and padding, white background, left aligned, no border |
| Expanded/hovered button | `#ccc` background; CSS pseudo-element switches plus/minus symbols |
| Collapsed content | `.content` has `display:none`, `overflow:hidden`, and horizontal padding of 18px |

Lato's regular/bold and normal/italic variants are declared with `@font-face`, preferring local fonts and otherwise fetching WOFF2 files from Google Fonts. Media queries currently apply only to the experience grid; the biography and publication tables rely on the viewport meta tag and percentage widths for limited fluid sizing. Check narrow screens when changing widths, long titles, or images rather than assuming the table layout will reflow well.

The custom `<name>`, `<heading>`, and `<papertitle>` tags are CSS element selectors, not JavaScript components. Changing those tags requires corresponding style updates. `.one`, `.two`, and `.fade` provide legacy 160px image-overlay/fade styling, and `span.highlight` defines a pale-yellow background (`#ffffd0`); these are not used by the current active publication markup.

## Common editing tasks

- **Biography or contact links:** Edit the `<!-- Self Intro -->` section of `index.html`. Keep the portrait and contact row consistent with the surrounding layout.
- **Selected news:** Edit the rows under `<!-- Selected News -->`; styles are scoped to `.news` and `.news-table`. Keep date columns compact and link only known project or event URLs.
- **Research experience:** Edit the list under `<!-- Research Experience -->` in `index.html` and its scoped `.experience*` rules in `stylesheet.css`. Preserve supplied role, date, research-focus, and honor wording; check all three grid layouts after changes.
- **CV:** Replace `data/RuihanGao_CV.pdf` to preserve the existing public URL, or update the link if a new filename is intentional. Check both local HTTP delivery and the live download when relevant: a working public link can still serve a different version until publication. Do not overwrite the user-supplied PDF while validating it.
- **Portrait/favicon:** Update the corresponding files in `data/` and, if necessary, both the image source and enclosing link in `index.html`. The alternate PNG icon is not currently referenced by the page.
- **Add a publication:** Copy a nearby active publication row in the appropriate table, add its teaser to `images/`, and update every title, author, venue/year, link, description, and image reference. Use descriptive image `alt` text for new or edited teasers. Add a PDF to `files/` only if it is meant to be hosted here. Keep the selected list's newest-first organization unless instructed otherwise.
- **Advisor links:** Wenzhen Yuan's links consistently use `https://siebelschool.illinois.edu/about/people/all-faculty/yuanwz`; avoid reintroducing her old CMU homepage URL.
- **Move a publication into Others:** Move the complete `<tr>` into the table inside `.content`; preserve the adjacent button/div relationship required by `script.js`.
- **Global appearance:** Edit `stylesheet.css`; inspect inline `style` attributes in `index.html` when a change does not affect spacing or widths as expected. The user explicitly chose 16px body text with the previous layout otherwise unchanged: preserve the 800px page width, original spacing, heading/title sizes, and font weights. Browser zoom was a source of perceived crowding; assess at 100% zoom before proposing layout changes.
- **Toggle behavior:** Edit `script.js` together with the relevant button/content CSS. The script runs after the page markup and does not use a DOM-ready wrapper.

Follow the surrounding indentation and formatting instead of reformatting the full HTML file. Use relative paths for local assets. Optimize new teaser assets for web delivery while keeping text and figures readable; do not unnecessarily recompress existing artwork. Keep stable public asset paths unless a rename is requested.

Preserve the template attribution and analytics integration during unrelated edits. Analytics uses a remote Statcounter script and tracking-image fallback; a local preview can still contact that service. External fonts and analytics are the runtime network dependencies; the publication toggle itself is dependency-free.

## Downloaded asset sources

The following assets were downloaded from the linked pages or official organization sites, or replaced by the user as noted. Keep local copies so the homepage does not depend on remote image hosting.

| Local asset in `images/` | Source |
| --- | --- |
| `cmu_icon.png` | User-supplied CMU wordmark, 151 × 52; replaces the downloaded favicon. |
| `roblox_icon.png` | `https://images.rbxcdn.com/905bd722ee0a6ceda3caacde54c0b081.png` (apple-touch icon linked by roblox.com) |
| `meta_icon.svg` | `https://static.xx.fbcdn.net/rsrc.php/yf/r/-7pQO6hUGK_.svg` (favicon linked by about.meta.com) |
| `astar_icon.webp` | User-supplied A*STAR wordmark, 256 × 97; replaces the downloaded favicon. |
| `ntu_icon.jpg` | User-supplied NTU logo, 1440 × 600. CSS clips surrounding white margins without changing the source pixels or clipping the crest/wordmark. |
| `NeuralCarving_teaser.png` | `https://ruihangao.github.io/NeuralCarving/assets/fish-poster.png` |
| `EvolvingGaussianSubspace_teaser.png` | `https://yuhan-wu.xyz/EvolvingGaussianSubspace/assets/teaser.png` |

## Existing quirks and checkout state

- `index.html` contains commented-out `bakedsdf_*` hover/video template examples. These are inactive examples/history. Their sample media paths do not need to exist, and they should not be copied as live publication code.
- Some existing HTML is permissive/legacy: old `<font>`/alignment attributes and unusual table markup around the contribution note. These are pre-existing issues. Avoid reproducing them in new content; scope any cleanup deliberately and verify its rendered effect. The biography rewrite fixed its unmatched paragraph and anchor tags.
- Many existing teaser images lack `alt` text, and the toggle lacks expanded-state ARIA attributes. Improve accessibility when relevant to the requested change without assuming those features already exist.
- On 2026-12-08, Git reported **244 pre-existing deleted JPEG files** under `files/mturk_TD_abl_lambertian/`, `files/mturk_TD_abl_textureless/`, `files/mturk_TD_lambertian/`, and `files/mturk_TD_textureless/`. These directories were absent from the working tree and are not referenced by active homepage markup. Recheck `git status` before editing; do not restore, stage, or discard unrelated deletions.
- At that review, all 29 distinct active local `href`/`src` targets in `index.html` existed. This is a baseline observation, not a guarantee for future edits or an audit of external destinations.

## Preview and validation

Run a static server from the repository root:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/`. There is no compilation or dependency installation required. For page changes:

1. Review `git status --short` before and after editing so unrelated work remains intact.
2. Check changed local image, PDF, stylesheet, and script paths for existence and exact case. Ignore inactive HTML comments when checking references.
3. Inspect the page at desktop and narrow/mobile widths for image proportions, wrapping, column widths, and spacing.
4. For video changes, check muted inline playback and looping, correct aspect ratio, and poster display before playback. Click **Others** twice to confirm expand/collapse and the plus/minus state. Confirm links and PDFs affected by the edit open correctly.
5. Check the browser console/network for relevant errors, separating local asset failures from blocked external fonts or analytics.
6. Run `git diff --check` and review the scoped diff. There is no repository-provided lint or test command; do not claim visual or external-link verification unless performed.

The repository name and README identify a GitHub Pages site, but this checkout has no workflow, `CNAME`, or site-generator configuration documenting deployment. Do not infer the configured publishing branch or treat a local edit as a deployment. Commit, push, or publish only when requested.
