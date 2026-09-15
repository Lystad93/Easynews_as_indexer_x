# CLAUDE.md

How this service works and ships — only what isn't obvious from the code.
For *what changed and why*, read `git log` (commit messages are the changelog).
For *configuration*, read `.env.example` — the authoritative, annotated list of
every knob. Nothing from it is duplicated here, so it can't drift.

## What this is

A Newznab-API bridge: Usenet automation tools (NZBHydra2, Prowlarr, Sonarr,
Radarr) search **Easynews** as if it were a Newznab indexer. The repo is the
artifact — no build step beyond the Docker image.

- `server.py` — Flask app, `/api` (Newznab `t=caps|search|movie|tvsearch|get`):
  query translation, result filtering/mapping to RSS, `.nzb` downloads.
- `easynews_client.py` — `EasynewsClient`: login, hedged search, NZB download.
- `query_replace.py` — per-title query rewrites (`EASYNEWS_QUERY_REPLACE`).
- `custom-titles.json` — curated title aliases, read once at startup; path
  overridable with `EASYNEWS_CUSTOM_TITLES_FILE`. A missing or malformed file
  is non-fatal (logged, treated as empty).


## Deploy

- `.github/workflows/docker-publish.yml` publishes to
  `ghcr.io/<owner>/<repo>` — the name comes from `${{ github.repository }}`,
  so it follows whichever repo the workflow runs in; nothing to edit in a fork.
- Tags come from the `VERSION` file (semver major / major.minor / full), plus
  the commit SHA and `latest` on the default branch. **Bump `VERSION`** when
  cutting a release, or the semver tags stay put.
- The `verify` job gates `build-and-push`: the Dockerfile only copies source
  in, so a syntax error would otherwise produce a green build and a container
  that crashes on start. Pull requests run the build **without** pushing.


## Verify locally

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python -m py_compile server.py easynews_client.py query_replace.py
.venv/bin/python -c "from server import APP"   # what gunicorn does
EASYNEWS_USER=… EASYNEWS_PASS=… NEWZNAB_APIKEY=key .venv/bin/python server.py
```

Every `/api` route needs the key, `t=caps` included — without it you get a
bare `401 Unauthorized`, which reads like a broken server:

```bash
curl 'http://localhost:8081/api?t=caps&apikey=key'
curl 'http://localhost:8081/api?t=search&q=matrix&apikey=key'
```

Bad Easynews credentials are **not** a startup failure: the warm-up login logs
a warning and searches return an empty RSS feed, so check the log before
blaming the query.

## Where the design rationale lives

Why-comments sit next to the code they explain — read them before changing
that area:

- Hedged/latency-bounded search, trust-empty, degraded tagging —
  `easynews_client.py: search_hedged`
- Endpoint 2.0 vs 3.0, URL building, advanced search, sorting —
  `easynews_client.py: _build_search_url*` (A/B helper:
  `easynews_endpoint_benchmark.sh`)
- Non-blocking login refresh + startup warm-up — `server.py: client()`,
  `_refresh_login_async`
- Result cache and what must never be cached — `server.py: _SEARCH_CACHE` and
  the cache-put site in the `/api` handler
- 0-result fallback (spelling variants, alt titles) —
  `server.py: _run_fallback_search`, `_spelling_variants`
- Season-only queries, title filters, category/anime detection —
  `server.py: _SEASON_ONLY_RE`, `filter_and_map`, `_detect_anime`
- Newznab category ids downstream clients actually accept —
  `server.py`, the `CATEGORY_*` block (Sonarr/Radarr drop results filed under
  an id they don't recognise)
- Language/codec metadata attrs (NZBHydra must pass attrs through to
  downstream clients) — `server.py`, the `META_*` block
- Direct-download URL alongside the `.nzb` link
  (`EASYNEWS_INCLUDE_DIRECT_URL`) — `server.py`, the item-building site

## Conventions

- Write descriptive commit messages — they are this project's changelog.
