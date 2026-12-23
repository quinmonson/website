# Website Principles and Architecture (for future AI-assisted maintenance)

Built from the GaryKing.org/mysite prompt (https://gking.harvard.edu/mysite/files/ACADEMIC_SITE_PROMPT.md).
The owner's information form and C.V. are the sources of truth; the owner's standing rules are in `SITE_PREFERENCES.md`, which wins over this file. The design follows the site the owner picked as a model, Matthew Fails's
(https://matthewfails.github.io/matthewfails-site/), whose source this site was adapted from: uppercase letter-spaced Raleway headings,
slate accent, hairline paper posts with an Abstract toggle. It sits on the prompt's warm earth-tone palette
with BYU royal blue (#0062b8) as a thin-rule accent and deep navy (#1d3f66) buttons.

## Stack
- Hugo extended **0.148.2** (the prompt says 0.147.0, but Blox v0.10.0 requires ≥ 0.148.2) + Hugo Blox `blox-tailwind` v0.10.0 via Go module, vendored in `hugo-site/_vendor/`.
- Blox compiles Tailwind v4 via `css.TailwindCSS`. This needs `@tailwindcss/cli` and `@tailwindcss/typography` from npm (see `package.json`).
- Pagefind is built after Hugo in CI, over `public/`.
- GitHub Pages project site: `baseURL: https://quinmonson.github.io/website/`. CI does NOT override baseURL (`configure-pages` can emit http://).

## Layout ownership
Most rendering is project-owned; Blox supplies the Tailwind pipeline, colour-theme plumbing, and helpers.
- `layouts/baseof.html`: shell with skip link, header, main, footer, and search modal.
- `layouts/_partials/site_head.html`: replaces Blox's head. It adds a custom favicon, self-hosted fonts, OG tags, `scholarly_meta.html`, and `mysite_meta.html`, and drops Blox's generator tag and icon.
- `components/headers/navbar.html`: brand = owner's name linking home; links on the right; search is an icon only (labelled in the mobile menu); hamburger on the right on mobile.
- `landing/list.html`: the homepage. A hero with a 4:5 portrait photo (rounded corners) on the left and the short intro from `content/_index.md` on the right (stacked on phones), with buttons for Bio & C.V., Research, Media, Contact, the C.V. PDF, and Google Scholar. Below it, Recent Publications: the 10 newest journal articles, books, and book chapters, with forthcoming items first. Reports, working papers, papers under review, and anything marked `home_exclude: true` are left out. `params.home_recent.count` changes the number. The rule is in `SITE_PREFERENCES.md`.
- Bio & C.V. is its own page, `content/bio/index.md`, built from the C.V.
- `publication/list.html`: the Research page. All items are server rendered with `data-tab`/`data-year`/`data-types`/`data-areas`; one vanilla JS IIFE handles tabs, search, area, type, year, sort, BibTeX export, and hash state (`#tab&area=…&q=…&years=…&types=…&sort=…`).
- `talk/list.html`: the Presentations page, conference papers from `content/talk/` grouped by year, newest first.
- `content/media/index.md`: the Media page. In the News shows the newest 10 stories from `data/news.yaml` through the `news` shortcode; Op-eds and Blog Posts and Public Talks and Workshops are plain Markdown.
- `content/news/index.md`: the full press list at `/news/`, grouped by year, from the same data file. It is linked from the Media page and is not in the menu.
- `_partials/work_single.html`: detail page for publications and talks. It never shows the publication_type label or repeats the title in the citation line.
- `_partials/related_finder.html`: See Also, computed at build time (explicit related_* → reverse `related_paper` → response-paper pinning → book editions → see_also → dataverse_url/inline Dataverse URL → area siblings (+3) → title tokens (+2), shared co-authors excluding owner (+1, with last-name fuzzy match), shared tags (+2); threshold 4, or 2 when fewer than 3 explicit picks; cap 8; title dedupe).
- Unused template leftovers, kept for possible future use: `software/` layouts, `_partials/people_list.html`, `data/coauthors.json`, `data/writings_legacy_map.json` (empty), and `data/featured_publications.yaml` (picks for the former homepage research areas grid). There is no People page. The `author` taxonomy is disabled (`disableKinds: [taxonomy, term]`).
- `content/_content.gotmpl` generates short-URL redirect pages from `data/redirects.yaml`.
- Tab assignment: `data/writings_legacy_map.json` first, then `publication_types`.

## Content decisions
- Content was parsed from the Oct 7 2026 C.V. (publications, presentations, positions, media). See `SITE_PREFERENCES.md` for how later C.V. updates are handled.
- Slugs are short, lowercase, and hyphenated. Never rename them: the folder name is the web address.
- Research areas on each item were assigned from titles; the owner may correct them.
- Discrepancies are flagged with `<!-- FLAG FOR OWNER -->` comments, never silently fixed in visible text.
- Student co-authors can be marked with `student_authors` (shown with a *).
- The C.V. PDF is `static/files/monson-cv.pdf`; `/cv/` redirects to it via `data/redirects.yaml`.
- No publisher cover images were added (optional `featured.jpg` per paper).

## Rules
- Subpath safety: templates use `relURL` without a leading slash; content uses `{{< staticrel "files/x.pdf" >}}`; `links:` urls have no leading slash. Menu `.URL` already includes the base path, so do not pass it through relURL again.
- One source of truth per fact; homepage intro ≠ bio; no process commentary on visible pages; labels in `i18n/en.yaml`.
- Always light mode. Colours are tokens in `assets/css/custom.css`.
- `params.mysite.credit` (false per form) and `params.mysite.discovery` (true per form).
- `params.google_site_verification` is not set in `hugo.yaml`. If it is ever set, `site_head.html` emits the Google Search Console `<meta name="google-site-verification">` tag; keep it from then on, or Search Console loses verification.
