# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Jinxiang Xie's academic personal homepage at https://jxtse.github.io — a Jekyll site published via GitHub Pages, forked from `RayeRen/acad-homepage.github.io`. Note: `CLAUDE.md` and `AGENTS.md` are git-ignored, so this file stays local.

## Local development

```bash
bash run_server.sh        # = bundle exec jekyll liveserve, serves on http://127.0.0.1:4000
bundle install            # first time, or after Gemfile changes
```

The site builds via the `github-pages` gem (Gemfile), which pins Jekyll to whatever GitHub Pages currently runs. The plugin allowlist in `_config.yml` mimics GitHub's `--safe` mode — any new plugin must be added to both `plugins:` and `whitelist:` to work in production.

Ruby/bundler notes (Ruby 3.4.1 on this machine): `webrick` is pinned to `~> 1.8.0` because Jekyll 3.10's servlet (`conditionally_inject_charset`) breaks on webrick 1.9.x. Live-reload uses Jekyll's built-in `--livereload` flag — do **not** reintroduce the `hawkins` gem; its servlet doesn't set `:MimeTypesCharset`, so it crashes Jekyll 3.10 on every request.

There is no JS bundler. `assets/js/main.min.js` is checked-in pre-built; `assets/js/_main.js` is the source but is excluded from the build via `_config.yml`.

## Architecture

**Content lives in three places:**
- `_pages/` — the top-level routes. `about.md` is `permalink: /` (the homepage); other pages (`cast.md`, `dsgram.md`, `skills.md`, `blog.md`) set their own permalinks and may opt out of the author sidebar with `author_profile: false`.
- `_posts/` — blog posts in `YYYY-MM-DD-slug.md` format, rendered via `_layouts/post.html`. Permalink shape is `/:categories/:title/`.
- `_data/navigation.yml` — masthead links (anchors into the homepage sections).

**Page chrome:** `_layouts/default.html` is the only real layout (`post.html` extends it). It composes `_includes/`: `head.html` + `head/custom.html` (favicon, project-page CSS, custom head), `masthead.html`, `sidebar.html` → `author-profile.html`, then `scripts.html` → `analytics.html` + `fetch_google_scholar_stats.html`. Project pages (cast/dsgram) pull in `assets/css/project-page.css` directly in their frontmatter content; the skills page uses `skills-page.css`.

**Styling:** `_sass/` is the Minimal-Mistakes-derived SCSS tree, compiled from `assets/css/main.scss`. Standalone CSS files (`accent-enhancements.css`, `project-page.css`, `skills-page.css`, `collapse.css`, `academicons.*`) live in `assets/css/` and are loaded via `<link>` tags rather than `@import`, so SCSS recompiles don't pick them up.

**Google Scholar citations** are pulled in via a two-step pipeline:
1. `.github/workflows/google_scholar_crawler.yaml` runs daily (08:00 UTC) and on `page_build`. It executes `google_scholar_crawler/main.py`, which uses `scholarly` to fetch citation data for the author ID set in repo secret `GOOGLE_SCHOLAR_ID` (currently hardcoded fallback `00fFhxQAAAAJ` in `main.py`). Output JSON is force-pushed to the `google-scholar-stats` branch.
2. `_includes/fetch_google_scholar_stats.html` fetches `gs_data.json` from that branch (via jsDelivr CDN when `google_scholar_stats_use_cdn: true`) and writes the total into `#total_cit` plus per-paper counts into `.show_paper_citations[data=…]` elements. The "data" attribute is the Google Scholar paper ID (`citation_for_view=…` segment).

If you edit `_config.yml`, the live-reload server will not pick up changes — restart `run_server.sh`.

## Known issues backlog

`CODE_REVIEW_IMPROVEMENTS.md` tracks 15 outstanding items from a prior review (invalid HTML in head, hardcoded SEO, crawler workflow modernization, missing favicon assets, dead `collapse.css/js`, etc.). Consult it before touching head includes, the SEO pipeline, the crawler workflow, or favicons — your change may already be on the list.
