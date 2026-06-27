# Setup — Tauon

Tauon Music Player runs on your desktop and does not expose your library to the
internet. To bridge it to the widget, you run a small **local poller**: it reads
the currently playing track from Tauon's HTTP API, fetches and processes the
album art, and pushes the result to your deployed server, which stores it in
Deno KV and serves the SVG.

```
Tauon (localhost:7814) → poller (deno task tauon) → server (Deno Deploy) → SVG
```

> Complete the shared **[Setup](Setup)** (deploy the server + create an
> `API_KEY`) before this page.

## Prerequisites

- The server is deployed and you know its URL (your `DEPLOY_URL`).
- Your `API_KEY` from the shared setup.
- [Deno 2.x](https://deno.land) installed locally.
- [Tauon Music Player](https://github.com/Taiko2k/Tauon) installed.

## Step 1 — Enable Tauon's HTTP API

The poller reads from Tauon's web API, which listens on `http://localhost:7814`
by default. Enable it in Tauon's settings.

> **TODO — image needed:** Screenshot of Tauon's settings showing where to
> enable the HTTP/web API. Delete this block and paste your screenshot here
> (GitHub uploads it and inserts an `<img>` tag automatically); set `width="800"`.

Verify it is running:

```bash
curl http://localhost:7814/api1/status
```

You should get a JSON response describing the current track.

## Step 2 — Configure the poller environment

The poller reads these environment variables:

| Variable | Required | Default | Purpose |
|----------|----------|---------|---------|
| `DEPLOY_URL` | **Yes** | — | Base URL of your deployed server |
| `API_KEY` | **Yes** | — | Must match the server's `API_KEY` |
| `TAUON_URL` | No | `http://localhost:7814` | Tauon's HTTP API base URL |
| `POLL_INTERVAL_MS` | No | `10000` | How often to poll, in milliseconds |

You can put these in a local `.env` file (see `.env.example`) or pass them
inline.

## Step 3 — Run the poller

From the project directory:

```bash
API_KEY=<your-secret> DEPLOY_URL=https://<project>.deno.net deno task tauon
```

On start it prints a banner, polls immediately, then polls every
`POLL_INTERVAL_MS`. It only sends an update when the track or playback status
actually changes, and it caches album art per album to avoid refetching.

> The poller must keep running for the widget to stay current. Leave it running
> in the background, or run it under a process manager (systemd, a launch agent,
> `pm2`, etc.) so it starts with your machine.

## Step 4 — Verify

With music playing in Tauon, check the debug endpoint:

```
https://<project>.deno.net/tauon/api/now-playing
```

It should return JSON for your current track. Then open the widget:

```
https://<project>.deno.net/tauon/now-playing.svg
```

## Step 5 — Embed it

Add the SVG to any Markdown file:

```markdown
![Now Playing](https://<project>.deno.net/tauon/now-playing.svg)
```

See **[Configure](Configure)** for layout, theme, font, and color options.

## Troubleshooting

- **`curl` to `localhost:7814` fails** — Tauon's API is not enabled, or Tauon is
  not running. Re-check Step 1.
- **Poller exits immediately** — `DEPLOY_URL` or `API_KEY` is missing; the poller
  requires both.
- **Widget never updates** — confirm the poller's `API_KEY` exactly matches the
  server's. A mismatch is rejected by the server.

More in **[Troubleshooting](Troubleshooting)**.
