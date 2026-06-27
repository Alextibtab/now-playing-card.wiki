# Reference

Consolidated reference for environment variables, endpoints, and project tasks.

## Environment variables

| Variable | Used by | Required | Default | Notes |
|----------|---------|----------|---------|-------|
| `API_KEY` | server + Tauon poller | Yes | — | Shared secret. Bearer auth for the Tauon ingest endpoint and the `?key=` gate for Spotify authorization |
| `PORT` | server | No | `8000` | Set automatically on Deno Deploy |
| `DEPLOY_URL` | Tauon poller | Yes | — | Base URL of the deployed server |
| `TAUON_URL` | Tauon poller | No | `http://localhost:7814` | Tauon HTTP API base URL |
| `POLL_INTERVAL_MS` | Tauon poller | No | `10000` | Poll interval in milliseconds |
| `LASTFM_API_KEY` | server | Yes (Last.fm) | — | Last.fm API key |
| `LASTFM_USERNAME` | server | Yes (Last.fm) | — | Last.fm username to display |
| `SPOTIFY_CLIENT_ID` | server | Yes (Spotify) | — | Spotify app Client ID |
| `SPOTIFY_CLIENT_SECRET` | server | Yes (Spotify) | — | Spotify app Client Secret |
| `SOURCE_CACHE_TTL_MS` | server (Last.fm/Spotify) | No | `30000` (min `5000`) | API response cache TTL |
| `LOG_LEVEL` | server + poller | No | `info` | `debug`/`info`/`warn`/`error` |
| `NO_COLOR` | server + poller | No | unset | Any value disables ANSI color in logs |

> `TIDAL_CLIENT_ID` / `TIDAL_CLIENT_SECRET` appear as commented placeholders in
> `.env.example`, but Tidal is **not implemented**.

## Endpoints

`<source>` is one of `tauon`, `lastfm`, `spotify`.

### Per source

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/<source>/now-playing.svg` | GET | The widget SVG |
| `/<source>/preview` | GET | HTML page showing all four visualisations |
| `/<source>/api/now-playing` | GET | Debug JSON of the current track |
| `/<source>/` | GET | JSON listing of that source's endpoints |
| `/tauon/api/now-playing` | POST | Poller ingest — requires `Authorization: Bearer <API_KEY>` |
| `/spotify/auth?key=<API_KEY>` | GET | Start Spotify OAuth (Spotify only) |
| `/spotify/callback` | GET | Spotify OAuth callback (Spotify only) |

### Global / utility

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | JSON listing of all sources and utilities |
| `/editor` | GET | Visual config editor |
| `/api/preview` | POST | Render arbitrary data + config to SVG (editor live preview) |
| `/api/search?q=` | GET | iTunes Search proxy (editor track search) |
| `/api/search/art?url=` | GET | Album-art processor (allows `*.mzstatic.com` only) |
| `/api/themes` | GET | Theme registry JSON |
| `/api/themes/<name>` | GET | A single theme's full config |

## Query parameters

See **[Configure](Configure)** for the full table of SVG query parameters.

## Project tasks (`deno.json`)

| Task | Command | Purpose |
|------|---------|---------|
| `dev` | `deno task dev` | Run the server locally (watch mode, `--unstable-kv`) |
| `tauon` | `deno task tauon` | Run the local Tauon poller |
| `check` | `deno task check` | Type-check `src/` |
| `test` | `deno task test` | Run tests |
| `fmt` | `deno task fmt` | Format code |

> Deployment uses the [`deno deploy`](https://docs.deno.com/runtime/reference/cli/deploy/)
> CLI or the Deno Deploy dashboard (see **[Setup](Setup)**) — there is no
> `deno task deploy`.

## Architecture

- **Push model (Tauon):** a local poller reads Tauon's API and POSTs to the
  server, which stores data in Deno KV; the SVG endpoint reads from KV.
- **Pull model (Last.fm, Spotify):** the server calls the upstream API on each
  request, with short-lived caching.

## Source code

[github.com/Alextibtab/now-playing-card](https://github.com/Alextibtab/now-playing-card)
