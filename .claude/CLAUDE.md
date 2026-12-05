# CLAUDE.md: david-vivian.github.io

Guidance for Claude Code on David A. Vivian's academic website, live at https://david-vivian.github.io/. Built with Quarto and published to GitHub Pages by a GitHub Actions workflow. Accuracy and a professional tone matter more than speed.

This repository is public: anything committed here, including this file, can be read on GitHub. Keep private or in-progress notes out of it.

This file lives in `.claude/` on purpose. Quarto renders every `.md` and `.qmd` file in the project except README, so a `CLAUDE.md` at the repo root would be published as a public page (`CLAUDE.html`, and indexed in site search). Do not add other Markdown files at the root unless they are meant to be pages.

## Branches and deployment (read before pushing)

- `main` holds the Quarto source. Pushing to `main` triggers `.github/workflows/quarto-publish.yml`, which renders the site and publishes it to `gh-pages`. Every push to `main` is a live, public change.
- `gh-pages` holds generated HTML only and is the repository's default branch, so a fresh clone (and a new cloud session branch) may start from it. Never edit it by hand or base work on it: check that `_quarto.yml` and `index.qmd` are present, and if not, recreate your branch from `origin/main`.
- Work on a feature branch. Do not push to `main` or merge into it without David's explicit approval, and do not open a PR unless asked.
- `claude/eager-dijkstra-by7985` was based on `gh-pages`. Its one change (removing "Freelance" from the El Encanto Hotel ESL entry) edited generated HTML and never reached `index.qmd`. Leave the branch alone unless asked.

## Building locally

- Needs Quarto (1.6.x works). If it is not installed, download the Linux tarball from the quarto-cli GitHub releases and run `quarto-<version>/bin/quarto`.
- Render one page: `quarto render teaching-demo.qmd`; the whole site: `quarto render`; preview: `quarto preview`.
- `.gitignore` excludes `/.quarto/` and `/_site/`. Never commit either.
- Confirm a page renders without errors before proposing a merge: a broken render breaks the deploy.

## Site structure and conventions

- Source files at the root: `_quarto.yml`, `custom.scss`, `index.qmd`, `teaching-demo.qmd`, `README.md`, `Vivian_CV.pdf`, `data/imgs/` (headshot.jpg, mangrove_website.jpg, martinique-volcano.jpg), and `.github/workflows/`.
- `_quarto.yml`: `type: website`, `output-dir: _site`, `Vivian_CV.pdf` under `resources`, `open-graph: true`. The navbar has one link (Home, to `index.qmd`) on a dark-green bar (`#1f4f4a`) with white text.
- Each page sets `format: html: theme: [cosmo, custom.scss]`. The home page also uses `toc: true` and `toc-location: left`.
- `index.qmd` is the whole academic site on one page: hero block, About, Education, Teaching Experience and Philosophy, Publications (Monograph, Journal Articles, Edited Volumes, Book Chapter, Interviews, Book Review, Under Review), Public Writing, Selected Presentations, Fellowships and Awards, Service, Contact. Top-level sections after About use `{.section-title}`.
- `teaching-demo.qmd` is unlisted: not in the navbar, `search: false`, and a `noindex` robots meta tag via `include-in-header`. Use the same pattern for any page David wants kept out of navigation and search engines. (Unlisted is not private: the source is public on GitHub.)
- `tutoring.qmd` uses the same unlisted pattern by David's choice: it is shared by direct link only. Never link it from the navbar, `index.qmd`, or any other page, and do not remove its `noindex` or `search: false`.
- The CV link on the home page has a cache-busting query, `Vivian_CV.pdf?v=YYYY-MM-DD`. When the PDF is replaced, update that date.
- The front-matter `description` is for search results and link previews only; `custom.scss` hides it on the page.

## Styling (custom.scss)

- Font: Georgia, serif, everywhere. David prefers serif and dislikes sans-serif defaults. Body text is black.
- Palette (CSS variables): accent `#1f4f4a` (mangrove green), link `#22706a`, link hover `#174e4a`, tint `#f2f6f4`, rule `#dfe7e4`.
- Existing classes: `.hero`, `.headshot`, `.hero-text`, `.hero-fields`, `.hero-tagline`, `.hero-link` (pill-style button links), `.about-row`, `.about-text`, `.about-photo`, `.about-img`, `.about-caption`, `.mangrove-banner`, `.mangrove-footer`, `.section-title`. Reuse these rather than inventing new styles; keep pages mobile-friendly (the file has 600px breakpoints).
- Match existing patterns: Markdown lists for entries, bracketed `[[link](url)]` after citations, italics for titles.

## Content rules

- Never invent or guess facts: names, dates, venues, titles, publication statuses, institutions, or rates. If something is unclear, ask David.
- Publication and presentation statuses (expected, forthcoming, under review, accepted) change often. Change them only when David gives the new status.
- Keep an academic register on the home page. Match the existing citation style (MLA-like: italics for book titles, quotation marks for article titles).
- Do not add private or personal information. Public contact details are only the email already on the home page, the CV, and ORCID (https://orcid.org/0009-0005-4482-3273). Never publish a street address or phone number.
- Plain text in prose; no bold in body copy except where the page already uses it (for example degree names in Education).

## Working style

- Be direct and concise. Ask before changing anything on the live site; show a diff or rendered preview first.
- Small, reviewable commits with short imperative messages, in the style of the existing history (for example, "Toxic Narratives: expected 2027; add Book Chapter (introduction)").
