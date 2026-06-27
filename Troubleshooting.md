# Troubleshooting

## The widget is blank or shows nothing

- **Check the source is configured.** Open the debug endpoint for your source:
  `https://<project>.deno.net/<source>/api/now-playing`. If it returns null or an
  error, the source is not set up correctly — revisit its setup page.
- **Check the server is up.** Open `https://<project>.deno.net/` — you should see
  a JSON listing of sources.
- **Check KV is bound.** Tauon updates and Spotify tokens are stored in Deno KV.
  If you skipped creating/binding the KV database, see **[Setup](Setup)** Step 5.

## My changes don't show up in my README

GitHub serves images through its Camo caching proxy. After you change query
parameters or your track changes, it can take a little while for the README to
reflect the update. Opening the raw SVG URL directly shows the current state
immediately.

## A color or size won't change from the URL

This is expected. Text colors, card colors, and dimensions **cannot** be set via
query parameters — only via a theme file. See **[Configure](Configure)** and
**[Themes](Themes)**.

## The font weight looks wrong

If the exact weight you requested is not published for that Google Font, the
server automatically falls back to the nearest available weight. Pick a weight
the font actually ships, or choose a different family.

## Tauon: widget never updates

- Confirm the poller is still running (it must stay running).
- Confirm `curl http://localhost:7814/api1/status` returns data — Tauon's HTTP
  API must be enabled.
- Confirm the poller's `API_KEY` exactly matches the server's `API_KEY`. A
  mismatch is rejected.
- The poller only sends when the track or status changes; if nothing is playing
  or paused, it intentionally skips updates.

## Spotify: `INVALID_CLIENT: Invalid redirect URI`

The Redirect URI registered in the Spotify dashboard must exactly match
`{DEPLOY_URL}/spotify/callback`, including the scheme and path. For local
testing, register `http://127.0.0.1:8000/spotify/callback` (the server rewrites
`localhost` to `127.0.0.1`). See **[Setup — Spotify](Setup-Spotify)**.

## Spotify: authorization link errors

The `?key=` value in `/spotify/auth?key=...` must equal the server's `API_KEY`.

## Last.fm: nothing renders

If `LASTFM_API_KEY` or `LASTFM_USERNAME` is missing, the server logs
`LastFM credentials not configured` and renders nothing. Set both — see
**[Setup — Last.fm](Setup-Last.fm)**.

## Reading logs

Set `LOG_LEVEL=debug` on the server (or the poller) for verbose output. Levels
are `debug`, `info`, `warn`, `error` (default `info`). On Deno Deploy, view logs
in the dashboard.

## Still stuck?

Open an issue at
[now-playing-card/issues](https://github.com/Alextibtab/now-playing-card/issues).
