# Site Preferences: Quin Monson's Website

This file holds Quin's standing rules for the website. Claude (or anyone else) must read it before making
any change, and follow it. When a rule here disagrees with `WEBSITE_PRINCIPLES.md`, `UPDATING.md`, or a habit
inherited from the template, this file wins.

It lives at the repository root, outside `hugo-site/`, so Hugo never publishes it.

**Keeping it current:** whenever Quin asks for an edit that reflects a lasting preference (not a one-time fix),
add it to "Quin's preferences" below in the same commit, with the date. If a new rule replaces an old one,
edit the old one instead of leaving both.

## Writing style

- Avoid dashes (em dashes, en dashes, and hyphens used as dashes) in site copy unless absolutely necessary.
  Rewrite with commas, periods, colons, parentheses, or "and".
- Year ranges follow the vita: a dash where the vita PDF uses one (e.g. awards "2022–2023"), and "to" where it
  uses "to" (e.g. positions "2014 to 2017", "2022 to present").
- Page ranges in citations use a dash (e.g. "45–67"). Quin confirmed this is fine (2026-12-08).
- Citations use "J. Quin Monson" (`params.owner.name`). The display name everywhere else is "Quin Monson".
- No process commentary on visible pages (nothing like "this page was generated from...").
  Notes for Quin go in hidden `<!-- FLAG FOR OWNER: ... -->` comments.

## Source of truth

- **The vita is the source of truth** for publications, presentations, positions, grants, and media items.
  The current one is "Quin Monson vita Oct 7 2026.docx".
- **Exception: Quin's manual edits.** If Quin changed something on the site by hand (wording, links, which items
  appear, research areas, abstracts, the bio text), a new vita must not undo it. When the vita and the site
  disagree on something Quin edited, keep the site version and ask Quin.
- Information that is on the site but not in the vita (abstracts, DOIs, PDF links, Dataverse links,
  research areas, media links Quin added) is kept, never deleted because the vita lacks it.

## Workflow for a new vita

1. `git pull` and read this file, `CLAUDE.md`, and `UPDATING.md`.
2. Extract the new vita's text. Check `git log` for files Quin edited by hand since the last vita update,
   so those edits are protected.
3. Compare the new vita to the current site, section by section:
   - Bio & C.V. page (`content/bio/index.md`): positions, education, honors, grants.
   - Research (`content/publication/`): new items, items that moved from forthcoming to published (see the 2026-12-23 rule on papers under review),
     changed citation details (volume, issue, pages, DOI).
   - Presentations (`content/talk/`, shown under the Presentations tab on Research): new conference papers.
   - Media (`content/media/index.md`): new op-eds, blog posts, and public talks.
4. Write a short change list for Quin: what will be added, changed, or removed, and anything ambiguous.
   Removals and anything that overrides an earlier manual edit need Quin's explicit OK.
5. Make the changes on a branch, following the existing file patterns (see Conventions). Never rename an
   existing publication or talk folder: the folder name is the web address.
6. Replace `hugo-site/static/files/monson-cv.pdf` with the new vita PDF if Quin supplies one.
7. Build and preview locally (steps in `CLAUDE.md`), check the affected pages, and show Quin.
8. Push to `main` only after Quin approves. Every push to `main` goes live in about two minutes.
9. Note the new vita's date in the "Source of truth" section above.

## Conventions (inferred from the site as built, Nov 2026)

- Pages in the menu: Home, Bio & C.V., Research, Teaching, Media, Contact. There is no Presentations page (see 2026-12-28). No People, Software, or Data pages unless Quin asks for them.
- One folder per paper in `content/publication/<short-slug>/index.md`; one per talk in `content/talk/<short-slug>/index.md`.
  Slugs are short, lowercase, and hyphenated. Copy an existing item as a template.
- Research areas: `public-opinion`, `campaigns-elections`, `survey-methods`, `religion-politics`,
  `election-administration`, `gender-representation`, `race-discrimination`
  (defined in `hugo-site/data/research_areas.json`).
- Talk `event:` lines read as a phrase that follows "presented at", e.g. "the 2024 annual meeting of the ...".
- Media items: one bullet each, newest first, under "In the News", "Op-eds and Blog Posts", or "Public Talks and Workshops",
  with co-authors in parentheses at the end.
- Button and section labels live in `hugo-site/i18n/en.yaml`, not in templates.
- Footer credit is off (`params.mysite.credit: false`); the invisible marker stays on (`discovery: true`).
- The Contact page shows Quin's BYU office phone, 801-422-8017 (see Quin's preferences, 2026-12-23).
- Discrepancies between sources are flagged with a hidden `FLAG FOR OWNER` comment, never silently fixed.

## Quin's preferences

Add new standing rules here, newest last, with the date and a few words of context.

- 2026-12-08: Created this file so vita updates respect Quin's manual edits and preferences.
- 2026-12-08: Dashes are fine for page ranges in citations.
- 2026-12-08: In BibTeX entries, `url` is the paper's "Publisher's Version" link when it has one; otherwise
  it is the paper's page on this site (`layouts/_partials/functions/bibtex.html`). Keep the link label exactly
  "Publisher's Version" on new papers so this works.
- 2026-12-08: Dashes are fine for year ranges. Match the vita PDF: dash where it uses a dash, "to" where it uses "to".
- 2026-12-08: Press coverage lives in `hugo-site/data/news.yaml` (one entry per story: title, url, outlet, date,
  optional date_display). The Media page's "In the News" section shows the newest 10; the full list, grouped by
  year, is at /news/ (not in the menu). Add stories to the data file only.
  Include stories where Quin is quoted or interviewed, or his own analysis or report is the subject.
  Leave out other people named Quinn Monson, library and bookstore listings, profile scraper sites, syndicated
  duplicates (Yahoo, AOL, KSL copies of Deseret News stories), academic citations, op-eds by others that
  quote him, and stories that only quote his co-authors. A weekly Google Alerts review proposes items; nothing is
  added without Quin's OK.
- 2026-12-23: Never say on a page that a paper is under review or name the journal reviewing it (that includes revise and
  resubmit), and have no filter category for such papers. Review is supposed to be anonymous. The paper itself may stay on
  the Research page with `publication_types: ["working_paper"]`, `status: "Unpublished paper"`, no `publication:` line, and
  the date it was last presented, so it does not sort to the top. The C.V. PDF stays exactly as Quin supplies it,
  including its Under Review section and phone number.
- 2026-12-23: The Contact page lists Quin's BYU office phone, 801-422-8017. Use this number even when the vita lists a
  different one, and do not replace it from a new vita unless Quin says so. The C.V. PDF keeps
  the phone number printed on the vita; the two are meant to differ.
- 2026-12-23: No campaign finance and interest groups research area (Quin does little work there now). Those papers go under
  American Campaigns and Elections. Quin reviewed the paper assignments by hand, so a new vita must not change them.
- 2026-12-23: The Teaching page (`content/teaching/index.md`) replaced Presentations in the menu. It lists only the most recent
  syllabus for courses taught fairly recently: course number, title, a one to two sentence description built from the syllabus,
  and a link. Only courses from the last two years get the longer entry. Syllabi are in
  `static/files/syllabi/`. Before adding one, remove Zoom links, meeting IDs, and passcodes, and check for personal
  details about students or teaching assistants.
- 2026-12-24: The Teaching page has two sections. "Recent Courses" has full entries. "Previous Courses" is one list ordered by course
  number: number, title, and a one-line description Quin approved, plus a syllabus link where one is posted. A course taught elsewhere goes last, with the
  university in parentheses. University 101 is listed without a syllabus, since Quin taught it only once.
- 2026-12-24: No intro sentence or subtitle on the Teaching page; the headings and labels speak for themselves.
- 2026-12-24: The bio on the Bio & C.V. page is in the first person and informal, with personal details Quin approved. The home page
  introduction stays short and in the third person. Quin approved both texts word for word, so a new vita must not rewrite them.
- 2026-12-28: No separate Presentations page. Conference papers are listed only on the Research page, under its Presentations tab.
  The old address (`/talk/`) forwards there, and each paper keeps its own detail page.
- 2026-12-28: The homepage is only the photo, short introduction, and buttons. No list of recent publications (this replaced
  the 2026-12-08 list of 10); visitors find everything on the Research page.
- 2026-12-28: The footer is one slim dark line: copyright with Quin's name (links to the home page) and BYU (links to byu.edu), then Email,
  Google Scholar, and Download C.V. links. Quin found the taller footer too big, so do not repeat the page menu there.
- 2026-12-28: Never link to Quin's BYU faculty page (`politicalscience.byu.edu/directory/quin-monson`) anywhere on the site. "Brigham Young
  University" on the home page and in the footer links to byu.edu. "Political Science" in the title on the home page and
  "Department of Political Science" on the Bio page link to the department's main page, politicalscience.byu.edu.
