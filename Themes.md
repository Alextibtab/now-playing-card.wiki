# Themes

A theme is a complete set of defaults for the card: colors, dimensions, fonts,
layout, and visualisation. Apply one by adding `?theme=<name>` to the widget
URL:

```
https://<project>.deno.net/tauon/now-playing.svg?theme=dracula
```

Any other [query parameters](Configure) you add are applied **on top** of the
theme.

## Built-in themes

| Name | `?theme=` value |
|------|-----------------|
| Default | `default` |
| Catppuccin Mocha | `catppuccin_mocha` |
| Catppuccin Latte | `catppuccin_latte` |
| Gruvbox Dark | `gruvbox_dark` |
| Gruvbox Light | `gruvbox_light` |
| Dracula | `dracula` |
| Nord | `nord` |
| Tokyo Night | `tokyo_night` |
| Rosé Pine | `rose_pine` |

### Gallery

> **TODO — images needed:** Capture one widget screenshot per theme (open each
> at `https://<project>.deno.net/tauon/now-playing.svg?theme=<name>`). Save each
> with the filename below, then replace the matching line in the list under this
> callout with the embed line shown.
>
> | Theme | Save screenshot as | Then add this line |
> |-------|--------------------|--------------------|
> | Default | `theme-default.png` | `![Default theme](theme-default.png)` |
> | Catppuccin Mocha | `theme-catppuccin_mocha.png` | `![Catppuccin Mocha](theme-catppuccin_mocha.png)` |
> | Catppuccin Latte | `theme-catppuccin_latte.png` | `![Catppuccin Latte](theme-catppuccin_latte.png)` |
> | Gruvbox Dark | `theme-gruvbox_dark.png` | `![Gruvbox Dark](theme-gruvbox_dark.png)` |
> | Gruvbox Light | `theme-gruvbox_light.png` | `![Gruvbox Light](theme-gruvbox_light.png)` |
> | Dracula | `theme-dracula.png` | `![Dracula](theme-dracula.png)` |
> | Nord | `theme-nord.png` | `![Nord](theme-nord.png)` |
> | Tokyo Night | `theme-tokyo_night.png` | `![Tokyo Night](theme-tokyo_night.png)` |
> | Rosé Pine | `theme-rose_pine.png` | `![Rosé Pine](theme-rose_pine.png)` |

You can fetch a theme's full configuration as JSON:

```
https://<project>.deno.net/api/themes          # list of all themes
https://<project>.deno.net/api/themes/<name>   # one theme's config
```

## The default theme

The `default` theme deliberately leaves card background, border, and the accent
colors **unset**, so they are derived dynamically from each track's album art.
That is why the default widget recolors itself to match the cover. Named themes
like `dracula` fix those colors instead, for a consistent look.

Default values: 800×200, title font `DotGothic16`, body font `Space Mono`,
`waveform` visualisation, album art on the left, left-aligned text, all fields
shown.

## Creating a custom theme

Colors and dimensions cannot be set through the URL, so a custom look lives in a
theme file. The easiest path:

1. Open the **[Editor](Editor)** (`/editor`).
2. Adjust colors, sizes, fonts, layout, and visualisation.
3. Click **Export Theme** to download the JSON.
4. Add the file to the repository at `themes/<your-theme>.json`. The name must
   match the pattern `^[a-z0-9_-]+$`.
5. To make it appear in the Editor's theme picker, also add an entry to
   `themes/registry.ts`. (Once the JSON exists, `?theme=<your-theme>` works
   directly even without the registry entry.)
6. Redeploy.

### Theme JSON fields

A theme is a full card config. Notable fields:

- **Dimensions:** `width`, `height`, `album_size`, `border_radius`
- **Text colors:** `text_primary`, `text_secondary`, `text_muted`
- **Card colors (optional):** `card_background`, `card_border` — omit to derive
  from album art
- **Accent colors (optional):** `highlight`, `accent`, `dominant` — omit to
  derive from album art
- **Layout:** `album_position` (`left`/`right`), `text_align`
  (`left`/`center`/`right`)
- **Toggles:** `show_status`, `show_title`, `show_artist`, `show_album`
- **Fonts:** `font_title_family`, `font_body_family`, `font_title_weight`,
  `font_body_weight`, `font_fallback`
- **Visualisation:** `visualisation` (`waveform`/`equalizer`/`orbs`/`particles`)
- **Idle label:** `idle_text` (up to 30 characters)

Colors must be `#rrggbb` hex. Font weights are hundreds in `100`–`900`. Invalid
themes are rejected and the widget falls back to the default.
