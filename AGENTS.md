# Agent Guidelines (`pschaus.github.io`)

This repository hosts Pierre Schaus's personal academic website (Jekyll, deployed from the `gh-pages` branch).

## Repository Layout
- `_data/publications.yml`: Single source of truth for all publications (grouped by year, newest first, with `Working papers` at the top).
- `_pages/publications.md`: Publications template, BibTeX generator, interactive filtering, and the **Publication Metrics & Venue Breakdown** dashboard.
- `_pages/phd.md`: Research team (PhD students, post-docs, visiting researchers, and completed PhD theses).
- `_pages/teaching.md`, `_pages/software.md`, `_pages/reviewing.md`, `_pages/contact.md`, `index.md`: Other site pages.
- `assets/publi/`: PDF files for publications.
- `assets/thesis/`: PDF files for completed PhD theses (`YYYY-lastname.pdf`).

## Rules When Adding or Updating a Paper
Whenever a paper is added or modified in `_data/publications.yml`, **you must also verify and update the publication metrics in `_pages/publications.md`**:

1. **Metadata in `_data/publications.yml`**:
   - Set `type` (`conference`, `journal`, `workshop`, `preprint`, `report`, or `book`) and `venue_short` (e.g., `AAAI 2027`, `CP 2026`, `CPAIOR 2026`, `Constraints`, `arXiv`).
   - Place the PDF in `assets/publi/` and set `link: "assets/publi/<filename>.pdf"`.
   - Include `award` if the paper received a Best Paper / Best Student Paper award.
2. **Update Metrics in `_pages/publications.md`**:
   - While publication counts, per-year charts, award counts, and existing venue counts are computed dynamically from `_data/publications.yml`, **check and update the following in `_pages/publications.md` every time a paper is added**:
     - **`CORE_RANKS`**: If the paper is in a conference not yet listed in `CORE_RANKS`, look up its official ranking directly on the CORE portal (`https://portal.core.edu.au/conf-ranks/`, latest ICORE edition — never guess) and add the normalized venue key (`'ACRONYM': 'A*' | 'A' | 'B'`) to `CORE_RANKS`.
     - **`SCHOLAR_STATS`**: Refresh `hIndex`, `i10Index`, `citations`, and `updated` (month/year) from Pierre Schaus's Google Scholar profile (`https://scholar.google.be/citations?user=5sYmY3EAAAAJ`).
     - Verify via `bundle exec jekyll build` that the new paper's `venue_short` normalizes cleanly into the intended venue group in the metrics table.

## Local Build & Verification
Run `bundle exec jekyll build` (or `./serve.sh` for local preview) to ensure there are no YAML or Liquid errors before committing and pushing to `origin/gh-pages`.
