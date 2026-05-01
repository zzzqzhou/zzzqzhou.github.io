# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Personal academic homepage for Ziqi Zhou (Ph.D. student at RIT), built with MkDocs + the Material theme. Deployed at https://zzzqzhou.github.io/. Most edits here are content updates (news, publications, education, awards) rather than code changes.

## Commands

```bash
# Live preview at http://127.0.0.1:8000 with auto-reload
mkdocs serve

# Build the static site into ./site
mkdocs build

# Deploy to the gh-pages branch (only if this directory is restored as a git repo)
mkdocs gh-deploy
```

The repo as it sits on disk is **not a git working tree** (`.git` is absent). The published site at `zzzqzhou.github.io` is presumably deployed from a separate clone — don't assume `git`-based workflows work here without first reinitializing or moving to the canonical clone.

## Architecture

- `mkdocs.yml` — single source of truth for site config: nav, theme, plugins (`search`, `minify`), markdown extensions, and the path (`docs/icons`) used by `pymdownx.emoji` for custom icons.
- `docs/` — the **active** content tree that mkdocs reads (matches `mkdocs.yml`'s implicit `docs_dir`).
  - `docs/index.md` is the entire visible site today; nav has only `Home`. The commented-out Portfolio section in `mkdocs.yml` is the historical shape if photography pages are revived.
  - `docs/icons/*.svg` — custom Material icons addressable as emoji shortcodes in markdown, e.g. `:c_v:`, `:google-scholar-new:`, `:graduation-cap:`. Shortcode = filename without `.svg`.
  - `docs/stylesheets/extra.css` — color utility classes (`.cv`, `.arxiv`, `.github`, `.gmail`, `.slides`, etc.) applied to icons inline via `{ .className }` attribute syntax (relies on the `attr_list` extension). Add a new class here when introducing a new colored icon link.
  - `docs/javascripts/config.js` — MathJax bootstrap; required because `pymdownx.arithmatex` is configured with `generic: true`.
  - `docs/files/` — downloadable CV/resume PDFs linked from `index.md`.
  - `docs/imgs/` — profile photos referenced from `index.md`.
- `other_docs/` — **parked / orphan content** (blog drafts, photography pages, Chinese-language index, publication stubs). Not wired into `mkdocs.yml` and not built. Treat as an archive; if reactivating, copy the needed files into `docs/` and add nav entries (don't change `docs_dir`).
- `site/` — `mkdocs build` output. Don't hand-edit; regenerate.

## Editing conventions in `index.md`

- Icon links use the `:icon-name:{ .colorClass }` pattern from `pymdownx.emoji` + `attr_list`. New socials/links should follow the same form rather than raw `<img>` tags.
- News and publication entries are plain bulleted markdown, with dates as `` `YYYY/MM` `` code spans for the highlighted look — keep that style when adding entries.
- Author's own name in the publication list is bolded (`**Ziqi Zhou**`) — preserve this when adding new papers.
