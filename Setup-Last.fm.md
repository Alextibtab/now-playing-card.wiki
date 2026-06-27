# Setup — Last.fm

Last.fm is the easiest source. The server calls the Last.fm API directly on each
request, so there is **nothing to run on your machine** — no poller, no local
process. Anything that scrobbles to Last.fm (Spotify, Apple Music, a desktop
player, etc.) will show up.

```
Last.fm API ← server (Deno Deploy) → SVG
```

> Complete the shared **[Setup](Setup)** (deploy the server) before this page.
> Last.fm does not use the `API_KEY` secret — it uses its own credentials below.

## Prerequisites

- The server is deployed and you know its URL.
- A [Last.fm](https://www.last.fm) account that is receiving scrobbles.

## Step 1 — Create a Last.fm API account

Go to **[last.fm/api/account/create](https://www.last.fm/api/account/create)**
and create an API account. You only need the **API key** it gives you (the
shared secret is not required for this widget).

> **TODO — image needed:** Screenshot of the Last.fm API account creation page
> showing where the API key appears (redact the actual key). Delete this block
> and paste your screenshot here (GitHub uploads it and inserts an `<img>` tag
> automatically); set `width="800"`.
<p align="center">
  <img width="800" alt="Last.fm API creation page" src="https://github.com/user-attachments/assets/7d3beec3-38d8-466c-b3b7-b65ab3f82bf3" />
</p>
## Step 2 — Set the credentials on the server

The server reads two environment variables for Last.fm:

| Variable | Required | Purpose |
|----------|----------|---------|
| `LASTFM_API_KEY` | **Yes** | The API key from Step 1 |
| `LASTFM_USERNAME` | **Yes** | The Last.fm username to display |

Set them with `deployctl` (or in the dashboard under **Settings → Environment
Variables**):

```bash
deployctl env set LASTFM_API_KEY <your-api-key> --project=now-playing
deployctl env set LASTFM_USERNAME <your-username> --project=now-playing
```

If either is missing, the server logs `LastFM credentials not configured` and
the Last.fm widget renders nothing.

## Step 3 — Verify

Open the widget:

```
https://<project>.deno.net/lastfm/now-playing.svg
```

While you are playing something the status shows **playing**; otherwise it shows
your **last-played** track. The debug endpoint returns the raw JSON:

```
https://<project>.deno.net/lastfm/api/now-playing
```

## Step 4 — Embed it

```markdown
![Now Playing](https://<project>.deno.net/lastfm/now-playing.svg)
```

See **[Configure](Configure)** for customization options.

## Notes

- Responses are cached briefly to respect Last.fm's rate limits. The cache TTL is
  controlled server-side by `SOURCE_CACHE_TTL_MS` (default 30000 ms, minimum
  5000 ms).
- If album art is missing from the recent-tracks response, the server makes a
  second call to fill it in, so most tracks still get artwork.

More in **[Troubleshooting](Troubleshooting)**.
