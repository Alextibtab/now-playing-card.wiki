# Editor

The visual editor lets you design your widget in the browser and copy the embed
snippet when you are happy with it. Open it at:

```
https://<project>.deno.net/editor
```

> **TODO — image needed:** Screenshot of the full visual editor interface at
> `/editor`. Delete this block and paste your screenshot here (GitHub uploads it
> and inserts an `<img>` tag automatically); set `width="800"`.

## What you can do

- **Search for a track** to preview against real album art (powered by the
  iTunes search API), so you can see how art-derived colors look.
- **Pick a base theme** from the dropdown.
- **Adjust everything:** layout (album position, text alignment), the field
  toggles, fonts and weights, the visualisation style, and — unlike the URL
  options — **colors and dimensions** too.
- **Live preview** updates as you change settings.

## Exporting your work

The editor produces two kinds of output:

1. **Embed snippet** — Markdown, HTML, or the raw URL for your current settings.
   The URL only includes options that differ from the defaults. For a named
   theme it emits just `?theme=<name>`.

2. **Export Theme** — downloads a theme JSON file. Use this when you have changed
   colors or dimensions, since those cannot be expressed as URL parameters. Add
   the exported file to `themes/<name>.json` (and `themes/registry.ts`) and
   redeploy — see **[Themes](Themes)**.

> **TODO — image needed:** Screenshot of the editor's embed snippet output and
> the **Export Theme** control. Delete this block and paste your screenshot here
> (GitHub uploads it and inserts an `<img>` tag automatically); set `width="800"`.

## When to use the URL vs. a theme file

- **URL parameters** are perfect for layout, fonts, visualisation, and the
  art-derived accent colors. Shareable, no redeploy needed. See
  **[Configure](Configure)**.
- **A theme file** is required for custom text/card colors and custom
  dimensions.

## Note

The editor's track search and live preview are conveniences for designing the
card; they do not change what your live widget shows. The live widget always
reflects your connected source.
