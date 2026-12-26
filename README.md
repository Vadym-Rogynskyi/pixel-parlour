# Pixel Parlour

A small, friendly pixel art and animation studio with onion skin, mirror drawing and sprite sheet export.

**Live site:** https://vadym-rogynskyi.github.io/pixel-parlour/

![Screenshot of Pixel Parlour](cover.jpg)

## What it does

- Pencil, fill, line, eraser and color picker
- Up to 12 animation frames with onion skin
- Mirror mode and shift controls
- Five limited palettes
- Exports PNG sprite sheets at any scale

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
