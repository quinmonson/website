# CLAUDE.md: quinmonson/website

Academic website for J. Quin Monson (Professor of Political Science, Brigham Young University).
Built from the GaryKing.org/mysite prompt and the owner's information form, using the structure of the
Matthew Fails site the owner chose as a design model. **Read `SITE_PREFERENCES.md` first and follow it**: it holds the owner's standing rules and the workflow for updating the site from a new vita, and it wins over the other docs. Then read `WEBSITE_PRINCIPLES.md` and `UPDATING.md` before changing anything. When the owner states a lasting preference, add it to `SITE_PREFERENCES.md` in the same commit.

## Workflow
1. `git pull` first; the owner may edit on github.com. Read `SITE_PREFERENCES.md`.
2. Make the change in `hugo-site/`.
3. Build and preview locally, check the affected pages, and show the owner.
4. Commit and push only after the owner approves.

## Local build and preview
Hugo extended >= 0.148.2, Go, and Node 20+.
```bash
cd hugo-site
export PATH=$PWD/node_modules/.bin:$PATH
npm install
hugo --gc --minify -d /tmp/site/website && npx pagefind --site /tmp/site/website
cd /tmp/site && python3 -m http.server 8765   # http://localhost:8765/website/
```

## Owner decisions
- Writing style: avoid dashes in site copy unless necessary.
- Footer credit `params.mysite.credit: false`; invisible marker `discovery: true` (from the form).
- The form asked to share name, institution, and email with the mysite team AFTER the site is published. Done Nov 20 2026; do not send again.
- Pages: Home (photo, short intro, and buttons only), Bio & C.V., Research, Teaching, Media (with the full press list at `/news/`, not in the menu), Contact. No Presentations page: conference papers are under the Presentations tab on Research, and `/talk/` forwards there. No People, Software, or Data pages (nothing provided on the form).
- Citations use "J. Quin Monson" (`params.owner.name`); display name is "Quin Monson".
- Content was parsed from the Oct 7 2026 C.V. Search for `FLAG FOR OWNER` for open questions.
