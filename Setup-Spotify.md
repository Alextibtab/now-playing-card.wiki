# Setup — Spotify

Spotify uses the server directly, like Last.fm, so **nothing runs on your
machine**. The difference is a one-time OAuth authorization: you grant the app
permission to read your playback, and the server stores the resulting tokens in
Deno KV (and refreshes them automatically).

```
Spotify API ← server (Deno Deploy, OAuth tokens in KV) → SVG
```

> Complete the shared **[Setup](Setup)** (deploy the server + create an
> `API_KEY`) before this page. Spotify uses `API_KEY` to gate the one-time
> authorization link.

> **A Spotify Premium account is required.** Following Spotify's
> [February 2026 developer access and platform security changes](https://developer.spotify.com/blog/2026-02-06-update-on-developer-access-and-platform-security),
> the playback endpoints this widget relies on are only available to Premium
> accounts. Free accounts will not work.

## Prerequisites

- The server is deployed and you know its URL (your `DEPLOY_URL`).
- Your `API_KEY` from the shared setup.
- A [Spotify](https://www.spotify.com) **Premium** account.

## Step 1 — Create a Spotify app

1. Go to the
   [Spotify Developer Dashboard](https://developer.spotify.com/dashboard).
2. Create a new app.
3. Note the **Client ID** and **Client Secret**.

> **TODO — image needed:** Screenshot of the Spotify Developer Dashboard app
> settings showing the Client ID and Client Secret (redact the secret). Delete
> this block and paste your screenshot here (GitHub uploads it and inserts an
> `<img>` tag automatically); set `width="800"`.

## Step 2 — Register the redirect URI

This is the step people get wrong most often. In your Spotify app settings, add
this **exact** Redirect URI:

```
https://<app>.deno.net/spotify/callback
```

It must match your `DEPLOY_URL` exactly, including `https://` and the
`/spotify/callback` path.

> **Local development note:** the server rewrites `localhost` to `127.0.0.1` when
> building the redirect URI. If you authorize against a local server, register
> `http://127.0.0.1:8000/spotify/callback` (not `localhost`).

> **TODO — image needed:** Screenshot of the Spotify app's **Redirect URIs**
> field with `{DEPLOY_URL}/spotify/callback` registered. Delete this block and
> paste your screenshot here (GitHub uploads it and inserts an `<img>` tag
> automatically); set `width="800"`.

## Step 3 — Set the credentials on the server

| Variable | Required | Purpose |
|----------|----------|---------|
| `SPOTIFY_CLIENT_ID` | **Yes** | Client ID from Step 1 |
| `SPOTIFY_CLIENT_SECRET` | **Yes** | Client Secret from Step 1 |
| `API_KEY` | **Yes** | Gates the authorization link (from shared setup) |

Add the two Spotify variables with the `deno deploy` CLI (or from the app's
settings in the dashboard). `API_KEY` was already set during the shared
**[Setup](Setup)**.

```bash
deno deploy env add SPOTIFY_CLIENT_ID <client-id> --secret
deno deploy env add SPOTIFY_CLIENT_SECRET <client-secret> --secret
```

## Step 4 — Authorize (one time)

Visit this URL in your browser, replacing `<your-secret>` with your `API_KEY`:

```
https://<app>.deno.net/spotify/auth?key=<your-secret>
```

You will be redirected to Spotify to approve access (scopes:
`user-read-currently-playing` and `user-read-recently-played`). After you
approve, Spotify redirects back to `/spotify/callback`, and the server stores
your tokens in KV.

> **TODO — image needed:** Screenshot of the successful authorization /
> callback confirmation screen after approving access. Delete this block and
> paste your screenshot here (GitHub uploads it and inserts an `<img>` tag
> automatically); set `width="800"`.

Tokens refresh automatically shortly before they expire, so this is a one-time
step unless you revoke access.

## Step 5 — Verify

```
https://<app>.deno.net/spotify/now-playing.svg
```

The widget shows your currently playing track (tracks **and** podcast episodes
are supported), or your most recently played track when nothing is playing. The
debug endpoint:

```
https://<app>.deno.net/spotify/api/now-playing
```

## Step 6 — Embed it

```markdown
![Now Playing](https://<app>.deno.net/spotify/now-playing.svg)
```

See **[Configure](Configure)** for customization options.

## Troubleshooting

- **`INVALID_CLIENT: Invalid redirect URI`** — the URI registered in the Spotify
  dashboard does not exactly match `{DEPLOY_URL}/spotify/callback`. Fix Step 2.
- **Authorization link returns an error** — the `?key=` value does not match the
  server's `API_KEY`.
- **Widget blank after authorizing** — make sure the KV database is created and
  bound (shared **[Setup](Setup)**, Step 5), since tokens are stored there.

More in **[Troubleshooting](Troubleshooting)**.
