# Setup

Setting up Now Playing has two parts:

1. **Deploy the server once** (this page).
2. **Connect a source** — follow the page for your source:
   **[Tauon](Setup-Tauon)** · **[Last.fm](Setup-Last.fm)** ·
   **[Spotify](Setup-Spotify)**.

The server is shared by every source, so you only do part 1 a single time.

## Prerequisites

- A [GitHub](https://github.com) account (to host the repo and embed the
  widget).
- A [Deno Deploy](https://deno.com/deploy) account (free tier is enough).
- [Deno 2.x](https://deno.land) installed locally — only required for the Tauon
  source or for local development. Last.fm and Spotify need nothing on your
  machine.

## Step 1 — Get the code

Either fork [now-playing-card](https://github.com/Alextibtab/now-playing-card)
on GitHub, or use the one-click deploy button in the README to clone it straight
into Deno Deploy.

## Step 2 — Create an API key

The API key is a shared secret. The server uses it to authenticate the Tauon
poller and to gate the Spotify authorization endpoint. Generate a strong random
value:

```bash
openssl rand -hex 32
```

Keep the output somewhere safe — you will set it on the server and reuse it in
the Tauon poller. **Never commit it to git.** The repository's `.env` is already
git-ignored; use `.env.example` as a template.

## Step 3 — Create the Deploy project

Deploy from the dashboard (the README's **Deploy on Deno** button) or from the
CLI. The CLI gives you an interactive wizard:

```bash
deno deploy create
```

Or create it non-interactively:

```bash
deno deploy create \
  --org <org-name> \
  --app now-playing \
  --source github \
  --owner <github-username> \
  --repo now-playing-card
```

## Step 4 — Set the API key on Deploy

```bash
deployctl env set API_KEY <your-secret> --project=now-playing
```

You can also set environment variables from the Deno Deploy dashboard under
**Settings → Environment Variables**. The server also reads an optional `PORT`
(defaults to `8000`); Deno Deploy sets this for you, so you rarely need it.

> **TODO — image needed:** Screenshot of the Deno Deploy dashboard
> **Settings → Environment Variables** panel (redact the secret values).
> Delete this block and paste your screenshot here (GitHub uploads it and
> inserts an `<img>` tag automatically); set `width="800"`.
<p align="center">
<img width="720" alt="Deno deploy env variables" src="https://github.com/user-attachments/assets/ee73b12a-7a75-4181-a5f3-7b24c6c0f01b" />
</p>

## Step 5 — Create and bind a KV database

The server stores Tauon updates and Spotify tokens in [Deno KV](https://docs.deno.com/deploy/kv/manual/).
In the Deno Deploy dashboard:

1. Open the project.
2. Go to **KV**.
3. Create a new KV database.
4. Bind it to the project.

KV is built in on Deno Deploy. For local development, KV needs the
`--unstable-kv` flag (already included in `deno task dev`).

## Step 6 — Verify the server

Open your deployed URL in a browser:

```
https://<project>.deno.net/
```

You should see a JSON listing of the available sources and utility endpoints. If
you do, the server is live.

## Next: connect a source

Pick the page that matches how you listen:

- **[Tauon](Setup-Tauon)** — Tauon Music Player on your desktop.
- **[Last.fm](Setup-Last.fm)** — scrobbles from any Last.fm-connected player.
- **[Spotify](Setup-Spotify)** — your Spotify account.

Then head to **[Configure](Configure)** to embed and customize the widget.
