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

## Step 1 — Deploy the app

In Deno Deploy your deployment is an **app**. Create it one of two ways.

### Option A — Deploy button (recommended)

Use the **Deploy on Deno** button:

[![Deploy on Deno](https://deno.com/button)](https://console.deno.com/new?clone=https://github.com/Alextibtab/now-playing-card)

It uses Deno's [Deploy Button](https://docs.deno.com/deploy/reference/button/)
flow: it clones the repo into your own GitHub account and sets it as the source
for a new app — no manual fork or app creation needed. The app starts deploying
immediately, but it will not fully work until you set the API key (Steps 2–3)
and the KV database (Step 4) below.

### Option B — CLI

Prefer the terminal? Fork
[now-playing-card](https://github.com/Alextibtab/now-playing-card), then create
the app with the
[`deno deploy`](https://docs.deno.com/runtime/reference/cli/deploy/) CLI. The
interactive wizard walks you through org, app name, source, and build settings:

```bash
deno deploy create
```

Or create it non-interactively from your fork:

```bash
deno deploy create \
  --org <org-name> \
  --app now-playing \
  --source github \
  --owner <github-username> \
  --repo now-playing-card \
  --runtime-mode dynamic \
  --entrypoint src/server.ts
```

To avoid passing `--org`/`--app` on every later command, set defaults once:

```bash
deno deploy switch --org <org-name> --app now-playing
```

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

## Step 3 — Set the API key

Add the secret from Step 2 as an environment variable. Mark it `--secret` so it
is hidden in the dashboard and CLI output:

```bash
deno deploy env add API_KEY <your-secret> --secret
```

You can also add it from the app's settings in the dashboard. The server reads
an optional `PORT` (defaults to `8000`); Deno Deploy sets this for you, so you
rarely need it.

<p align="center">
<img width="720" alt="Deno deploy env variables" src="https://github.com/user-attachments/assets/0fca2adc-1a3e-4634-81fb-df52f53da423" />
</p>

## Step 4 — Provision a KV database and assign it

The server stores Tauon updates and Spotify tokens in
[Deno KV](https://docs.deno.com/deploy/kv/manual/). Databases are provisioned at
the **organization** level, then assigned to an app:

```bash
# Provision a Deno KV database in your org
deno deploy database provision now-playing-kv --kind denokv --org <org-name>

# Assign it to your app
deno deploy database assign now-playing-kv --app now-playing
```

You can do the same from the dashboard: provision at the org databases page,
then assign it on the app's **Databases** page. For local development, KV needs
the `--unstable-kv` flag (already included in `deno task dev`).

<p align="center">
<img width="720" alt="Deno deploy database" src="https://github.com/user-attachments/assets/8c549ff3-08c8-4768-8227-e1246e9ba2c4" />
</p>

## Step 5 — Verify the server

Open your deployed URL in a browser:

```
https://<app>.deno.net/
```

You should see a JSON listing of the available sources and utility endpoints. If
you do, the server is live.

## Next: connect a source

Pick the page that matches how you listen:

- **[Tauon](Setup-Tauon)** — Tauon Music Player on your desktop.
- **[Last.fm](Setup-Last.fm)** — scrobbles from any Last.fm-connected player.
- **[Spotify](Setup-Spotify)** — your Spotify account.

Then head to **[Configure](Configure)** to embed and customize the widget.
