# Now Playing

A minimalist "now playing" widget for GitHub READMEs. It renders the track you
are currently listening to as a pure SVG, so it works inside any GitHub
Markdown file (no JavaScript, no `foreignObject`).

<p align="center">
  <img src="https://now-playing.alextibtab.deno.net/tauon/now-playing.svg" alt="Now Playing Widget" />
</p>

## How it works

You deploy the server once (Deno Deploy, one click or one CLI command), then
connect one or more **sources**. The server turns whatever you are playing into
an SVG at a stable URL that you embed in your README.

## Pick your source

Each source has a different setup path. Start with the one that matches the app
or service you listen with.

| Source | Best for | What you run | Difficulty |
|--------|----------|--------------|------------|
| **[Tauon](Setup-Tauon)** | [Tauon Music Player](https://github.com/Taiko2k/Tauon) on your desktop | A small local poller process | Medium |
| **[Last.fm](Setup-Last.fm)** | Anyone who scrobbles to Last.fm | Nothing — server only | Easy |
| **[Spotify](Setup-Spotify)** | Spotify listeners | Nothing — server only (one-time OAuth) | Medium |

> **Tidal** is referenced in the code but is **not implemented yet**.

## Next steps

1. **[Setup](Setup)** — deploy the server, then connect your source.
2. **[Configure](Configure)** — customize layout, fonts, colors, and
   visualisation with URL options, then grab the embed snippet.
3. **[Themes](Themes)** — browse the built-in themes or build your own.
4. **[Editor](Editor)** — design your widget visually in the browser.

Need help? See **[Troubleshooting](Troubleshooting)** and the
**[Reference](Reference)**.
