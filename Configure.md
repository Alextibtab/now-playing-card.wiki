# Configure

Once a source is working, you customize the widget by adding query parameters to
the SVG URL. The base URL is:

```
https://<project>.deno.net/<source>/now-playing.svg
```

where `<source>` is `tauon`, `lastfm`, or `spotify`.

## Embed snippets

**Markdown:**

```markdown
![Now Playing](https://<project>.deno.net/tauon/now-playing.svg)
```

**HTML:**

```html
<img src="https://<project>.deno.net/tauon/now-playing.svg" alt="Now Playing" width="800" />
```

> Prefer building these visually? The **[Editor](Editor)** generates the URL and
> the embed snippet for you.

## Options

Combine parameters with `&`, for example:

```
.../tauon/now-playing.svg?theme=dracula&vis=orbs&position=right
```

| Parameter | Values | Default | Description |
|-----------|--------|---------|-------------|
| `theme` | any built-in theme name | `default` | Base theme — see **[Themes](Themes)** |
| `vis` | `waveform`, `equalizer`, `orbs`, `particles` | `waveform` | Animated visualisation style |
| `position` | `left`, `right` | `left` | Which side the album art sits on |
| `align` | `left`, `center`, `right` | `left` | Text alignment |
| `showStatus` | `1`/`0` (or `true`/`false`) | `1` | Show the status line |
| `showTitle` | `1`/`0` | `1` | Show the track title |
| `showArtist` | `1`/`0` | `1` | Show the artist |
| `showAlbum` | `1`/`0` | `1` | Show the album name |
| `fontTitleFamily` | Google Font name | `DotGothic16` | Font for the title |
| `fontBodyFamily` | Google Font name | `Space Mono` | Font for body text |
| `fontTitleWeight` | `100`–`900` | `400` | Title font weight |
| `fontBodyWeight` | `100`–`900` | `400` | Body font weight |
| `highlight` | `#rrggbb` | from album art | Highlight / status color |
| `accent` | `#rrggbb` | from album art | Accent color |
| `dominant` | `#rrggbb` | from album art | Dominant background color |
| `idleText` | up to 30 chars | `LAST PLAYED` | Label shown when not actively playing |

Invalid values are ignored and fall back to the theme or default — the widget
will not error.

## Important: what query parameters can and cannot change

Query parameters cover layout, fonts, visualisation, the three art-derived
accent colors, and visibility toggles. They **cannot** change:

- **Text colors** — `text_primary`, `text_secondary`, `text_muted`
- **Card colors** — `card_background`, `card_border`
- **Dimensions** — `width`, `height`, `album_size`, `border_radius`

To change those, use a **theme file**. Design it in the **[Editor](Editor)**,
click **Export Theme**, and add the JSON to the project (see **[Themes](Themes)**).
This is the single most common point of confusion, so if a color or size won't
change via the URL, that is expected — it needs a theme.

## Fonts

`fontTitleFamily` and `fontBodyFamily` accept any
[Google Fonts](https://fonts.google.com) family name. Fonts are fetched at
render time, subset to just the characters in use, and embedded directly in the
SVG (GitHub strips external resources, so embedding is required).

If the exact weight you request is not available, the server falls back to the
nearest available weight automatically. Font family names are limited to 100
characters.

## Visualisations

Four animated styles are available via `vis`: `waveform`, `equalizer`, `orbs`,
and `particles`. To compare all four side by side for a source, open its preview
page:

```
https://<project>.deno.net/<source>/preview
```

## Tips

- GitHub serves images through a caching proxy (Camo). After you change options,
  the widget may take a little while to update in your README.
- Keep `width` consistent between the SVG and the `width` attribute in an HTML
  embed for crisp rendering.
