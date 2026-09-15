# [☕ Please support my work on Buy Me a Coffee](https://buymeacoffee.com/gaikwadsank)

# Easynews Newznab-like server

Flask server that bridges Easynews search to a Newznab-like API, so you can add it to **Prowlarr** or **NZBHydra2** as a custom indexer and pull NZBs from it (and feed those into **Sonarr**, **Radarr**, **AIOStreams**, Stremio, and friends). Video-only, sorted by relevance, filters files smaller than 100 MB.

Credentials are the only required configuration. Everything below is optional and defaults to the behaviour described here — see **[`.env.example`](.env.example)** for the fully annotated list of knobs.

## How search behaves

**It answers before your indexer gives up.** Each search is capped by a hard budget (`SEARCH_BUDGET_SECONDS`, default `3.3`). If Easynews hasn't replied within `SEARCH_HEDGE_AFTER_SECONDS` (default `1.2`), a second request is fired in parallel and the first good answer wins; `SEARCH_ATTEMPT_TIMEOUT_SECONDS` (default `2.5`) kills a single hung connection. The budget is meant to sit *under* your downstream indexer's timeout — NZBHydra2's, for instance — so a slow Easynews response can't reach that client as "0 results". A valid HTTP-200 empty result returns immediately rather than burning the remaining attempts (`SEARCH_TRUST_EMPTY`, default on), which drops no-result queries from ~3.3 s to ~0.3 s.

**Logins never block a search.** The session is warmed up at startup and refreshed on a background thread, so no search ever waits on a re-login.

**Either Easynews search endpoint.** `EASYNEWS_SEARCH_API=2.0` (solr) or `3.0` (the newer JSON API, ~3× smaller payload). `EASYNEWS_SEARCH_URL_TEMPLATE`, `EASYNEWS_BASE_URL` and `EASYNEWS_RESULTS_KEY` override host, URL shape and JSON shape; `easynews_endpoint_benchmark.sh` times both so you can A/B which is faster from where you run it. `EASYNEWS_PAGINATE=true` with `EASYNEWS_MAX_PAGES=<n>` fetches extra pages concurrently, deduped, and respects `numPages` so single-page queries cost nothing extra.

**Language and codec metadata.** Subtitle, audio and codec tracks are emitted as `newznab:attr` (`subs`, `language`, `video`, `audio`), so downstream tools can filter on them — AIOStreams reads `subs` as subtitle languages and `language` as audio languages. `EASYNEWS_REQUIRE_SUBS=nor` (or per-request `&subs=nor,swe`) keeps only releases with matching subtitle tracks, and `EASYNEWS_EXTRA_TERMS=nordic,norsk` runs `"<query> <term>"` in parallel and merges the results, surfacing language-tagged releases that relevance ranking would otherwise bury past page 1.

**Result hygiene.** Identical hashes are deduplicated (keep-first, or keep-newest with `EASYNEWS_DEDUP_KEEP_NEWEST`, since older identical posts are often dead). Connector words (`and`, `of`, `the`…) are stripped from the Easynews query by `EASYNEWS_STRIP_STOPWORDS` — Easynews AND-matches every word, so one missing word zeroes out the search — while filtering still uses the full token set, leaving precision unchanged. Virus-flagged items are always dropped; password-flagged ones are dropped by default and kept with `EASYNEWS_ALLOW_PASSWORD=true` (the flag is often a false positive on video). A query that finds nothing retries with spelling variants and alternate titles, including the curated aliases in [`custom-titles.json`](custom-titles.json).

## Setup (Docker Compose — recommended)

1. Copy and fill in the env file:

```bash
cp .env.example .env
# edit .env: set EASYNEWS_USER, EASYNEWS_PASS, and change NEWZNAB_APIKEY
```

2. Start it:

```bash
docker compose up -d
```

To apply changes to `.env` afterwards, re-run `up -d` — no rebuild needed:

```bash
docker compose pull
docker compose up -d
```

`docker-compose.yml` also carries two commented-out extra instances — one tuned for subtitle-language targeting, one for anime — that you can run alongside the default. Every knob is read at startup, so a second container is how you get a differently tuned search without disturbing the first.

## Setup (Docker, standalone)

### Pull from GitHub Container Registry

```bash
docker pull ghcr.io/sanket9225/easynews_as_indexer:latest
```

Run the published image (Linux/macOS shells):

```bash
docker run --rm -d -p 8081:8081 \
	-e EASYNEWS_USER=your_easynews_username \
	-e EASYNEWS_PASS=your_easynews_password \
	-e NEWZNAB_APIKEY=testkey \
	-e PORT=8081 \
	ghcr.io/sanket9225/easynews_as_indexer:latest
```

> The published image currently includes `linux/amd64` and `linux/arm64` manifests.

Windows PowerShell equivalent:

```powershell
docker run --rm -d -p 8081:8081 ^
	-e EASYNEWS_USER=your_easynews_username ^
	-e EASYNEWS_PASS=your_easynews_password ^
	-e NEWZNAB_APIKEY=testkey ^
	-e PORT=8081 ^
	ghcr.io/sanket9225/easynews_as_indexer:latest
```

To tail logs from the detached container run `docker logs -f <container-id>`.

## Setup (Local)

1. Create and activate a Python 3.11+ virtual environment:

```
# Windows (PowerShell)
python -m venv .venv
.venv\Scripts\Activate.ps1

# Linux / macOS (bash/zsh)
python3 -m venv .venv
source .venv/bin/activate
```

2. Install dependencies:

```
pip install -r requirements.txt
```

3. Configure credentials and API key. Create a `.env` file in the repo root:

```
EASYNEWS_USER=your_easynews_username
EASYNEWS_PASS=your_easynews_password
NEWZNAB_APIKEY=testkey
```

4. Run the server:

```
python server.py
```

It starts on `http://127.0.0.1:8081`.

> Bad Easynews credentials are not a startup failure: the warm-up login logs a warning and searches return an empty feed. If you get no results, check the log before blaming the query.

## Endpoints

- Caps: `GET /api?t=caps&apikey=<key>`
- Search (video-only): `GET /api?t=search&q=<query>&apikey=<key>&limit=<n>&minsize=<MB>`
	- Default `limit=100`, `minsize=100` (MB)
	- Also supports `t=movie` and `t=tvsearch`
	- **Strict matching** is enabled by default for `t=movie` and `t=tvsearch` (requires title to contain all query words); disabled for plain `t=search`
	- Optional `strict=0|1` overrides title matching strictness per request
	- Movie search accepts `year=<YYYY>` to bias results; TV search accepts `season=<NN>` and `ep=<NN>` (automatically appended as `SxxEyy` in the Easynews query)
	- Optional `subs=<lang>` filters to matching subtitle tracks per request (`&subs=nor,swe`; `&subs=` disables it for that request)
- Download NZB: `GET /api?t=get&id=<encoded>&apikey=<key>`
	- Filename equals the item title

Every `/api` route requires the key, `t=caps` included — without it the response is a bare `401 Unauthorized`.

## Configuration

Set these in `.env` (or as `-e` flags) and restart; all are read at startup. See **[`.env.example`](.env.example)** for the full annotated reference — that file is the source of truth for defaults.

| Variable | Default | Purpose |
|---|---|---|
| `EASYNEWS_USER` / `EASYNEWS_PASS` | — (required) | Easynews account |
| `NEWZNAB_APIKEY` | `testkey` | Key clients use to authenticate to this server — change it |
| `PORT` | `8081` | Listen port |
| `SEARCH_BUDGET_SECONDS` | `3.3` | Hard cap per search — keep under your indexer's timeout |
| `SEARCH_HEDGE_AFTER_SECONDS` | `1.2` | Fire a parallel hedge request after this delay |
| `SEARCH_ATTEMPT_TIMEOUT_SECONDS` | `2.5` | Per-request read timeout |
| `SEARCH_TRUST_EMPTY` | `true` | Return a fast valid "0 results" instead of retrying |
| `EASYNEWS_KEEPALIVE` | `true` | Keep a warm TLS connection during idle gaps |
| `EASYNEWS_KEEPALIVE_INTERVAL_SECONDS` / `_IDLE_SECONDS` | `45` / `40` | Keepalive ping cadence and idle threshold |
| `EASYNEWS_SEARCH_API` | `2.0` | `2.0` (solr) or `3.0` (newer JSON API) |
| `EASYNEWS_SEARCH_URL_TEMPLATE` | — | Full search-URL override (`{base}`/`{query}`/`{page}`/`{per_page}`) |
| `EASYNEWS_META_SUBS` / `_AUDIO` / `_CODECS` | `true` | Emit subtitle/audio/codec `newznab:attr` |
| `EASYNEWS_REQUIRE_SUBS` | — | Keep only releases with matching subtitle tracks (e.g. `nor`) |
| `EASYNEWS_EXTRA_TERMS` | — | Extra parallel `"<query> <term>"` searches (e.g. `nordic`) |
| `EASYNEWS_STRIP_STOPWORDS` | `true` | Drop connector words from the Easynews query |
| `EASYNEWS_ALLOW_PASSWORD` | `false` | Keep password-flagged results (virus-flagged always dropped) |
| `EASYNEWS_DEDUP_KEEP_NEWEST` | `false` | On identical-hash dupes, keep the newest post |
| `EASYNEWS_INCLUDE_DIRECT_URL` | `true` | Emit a direct download URL alongside the `.nzb` link |
| `IGNORE_SEASON_PACKS` | `false` | Skip season-only queries Easynews rarely has |
| `EASYNEWS_DISABLE_FILTERS` | `false` | Skip title-matching filters (validity checks stay on) |
| `EASYNEWS_PAGINATE` / `EASYNEWS_MAX_PAGES` | `false` / `1` | Fetch extra result pages (deduped) |

## Prowlarr / NZBHydra2 integration

Add a Newznab (generic) indexer:
- URL: `http://127.0.0.1:8081` — or the container name on your Docker network, e.g. `http://easynews_as_indexer:8081`
- API Key: the `NEWZNAB_APIKEY` from your `.env`

> If you route through NZBHydra2, keep its own indexer timeout comfortably above `SEARCH_BUDGET_SECONDS` (~4 s against the default 3.3 s).

---

## [☕ If this project helps you, consider buying me a coffee](https://buymeacoffee.com/gaikwadsank)
