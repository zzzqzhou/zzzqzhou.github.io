# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repo purpose

Personal academic homepage for Ziqi Zhou, deployed to GitHub Pages at https://zzzqzhou.github.io. Built on the AcadHomepage Jekyll template (a fork lineage of mmistakes/minimal-mistakes via academicpages).

## Local development

```bash
bundle install                              # one-time, installs github-pages + jekyll plugins from Gemfile
bash run_server.sh                          # = bundle exec jekyll serve --livereload  → http://127.0.0.1:4000
bundle exec jekyll build                    # build to _site/ without serving
```

There are no tests, no linter, and no JS build step — Jekyll compiles SCSS from `_sass/` + `assets/css/main.scss` directly. After editing `_config.yml`, restart the server (Jekyll does not hot-reload config).

## Where content vs. structure lives

- **`_pages/about.md`** — the entire visible homepage (bio, news, publications, education, awards, services). It is a single long Markdown file with embedded HTML; almost all content edits happen here. `permalink: /` makes it the site root.
- **`_config.yml`** — site identity, author profile (sidebar), Google Scholar / analytics IDs, plugin allowlist. `google_scholar_stats_use_cdn: true` switches the live-citation fetch between jsDelivr and raw.githubusercontent.com.
- **`_data/navigation.yml`** — top-nav entries.
- **`_includes/`** — partials assembled by `_layouts/default.html`. Custom additions to `<head>` go in `_includes/head/custom.html` (e.g. extra CSS links). `_includes/fetch_google_scholar_stats.html` is the client-side script that pulls live citation counts.
- **`_sass/` + `assets/css/`** — base theme styles in `_sass/`; site-specific overrides in `assets/css/accent-enhancements.css`, `project-page.css`, `skills-page.css`. `assets/css/main.scss` is the SCSS entry that imports `_sass/_*.scss`.

## Google Scholar citation pipeline

Citations on the homepage are populated at runtime, not at build time:

1. `google_scholar_crawler/main.py` runs in GitHub Actions (scheduled daily 08:00 UTC + on push). It calls `scholarly` with the `GOOGLE_SCHOLAR_ID` repo secret and writes `results/gs_data.json` + `results/gs_data_shieldsio.json`.
2. The Action commits those JSON files to a separate **`google-scholar-stats`** branch.
3. The browser fetches that JSON via jsDelivr (`cdn.jsdelivr.net/gh/<repo>@google-scholar-stats/...`) and injects citation counts into elements with `id="total_cit"` or class `show_paper_citations` (whose `data` attribute is the Scholar paper ID).

Editing publications in `about.md` only changes the listing; live citation numbers come from this branch. The crawler folder is excluded from the Jekyll build via `_config.yml`.

## Things easy to miss

- `_config.yml` `exclude:` drops `docs/`, `mkdocs/`, `google_scholar_crawler/`, `Gemfile`, `README`, etc. from the published site — don't put site content there.
- `.gitignore` excludes `CLAUDE.md`, `AGENTS.md`, `_site/`, `push.sh`, `.claude/settings.local.json` — agent/scratch files won't be committed by accident, but also won't be visible to other clones.
- The `GOOGLE_SCHOLAR_ID` in `google_scholar_crawler/main.py` is a hardcoded fallback; the Action reads from the env var (repo secret) at runtime.
- Publication images live in `images/pub_images/` and are referenced by relative path from `about.md`.
