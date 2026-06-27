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

## Step 3 — Create the app

In Deno Deploy, your deployment is an **app**. Create one from the dashboard
(the README's **Deploy on Deno** button), pointing it at your fork of the repo.

## Step 4 — Set the API key

In your app's settings, add an environment variable named `API_KEY` with the
secret you generated in Step 2.

The server also reads an optional `PORT` (defaults to `8000`); Deno Deploy sets
this for you, so you rarely need it.

<p align="center">
<img width="720" alt="Deno deploy env variables" src="https://github.com/user-attachments/assets/0fca2adc-1a3e-4634-81fb-df52f53da423" />
</p>

## Step 5 — Provision a KV database and link it

The server stores Tauon updates and Spotify tokens in
[Deno KV](https://docs.deno.com/deploy/kv/manual/). Databases are provisioned at
the **organization** level, then linked to an app.

1. Go to your organization's databases page
   (`console.deno.com/<org>/~/databases`).
2. Provision a new **KV** database.
3. Open your app's **Databases** page
   (`console.deno.com/<org>/<app>/databases`).
4. Link the KV database to the app.

For local development, KV needs the `--unstable-kv` flag (already included in
`deno task dev`).

<p align="center">
<img width="720" alt="Deno deploy database" src="https://github.com/user-attachments/assets/8c549ff3-08c8-4768-8227-e1246e9ba2c4" />
</p>

## Step 6 — Verify the server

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
