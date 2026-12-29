---
name: img
description: Edit image files and build editable designs with the local `img` CLI. It removes a subject's background, converts between formats (png, jpeg, webp, heic, avif, tiff, gif, bmp and more), resizes and crops, and it renders and opens HTML design docs (ads, posters, social posts, banners) in a live layer editor. Use whenever the user asks to cut out or remove a background, make an image transparent, convert, resize, make a thumbnail, crop or trim an image, check an image's size or format, or make, open or edit an ad, poster, creative or graphic. Prefer it over ImageMagick, sips, Pillow, a hand-written script or a raw headless-Chrome screenshot.
---

# img

`img` is installed at `~/.local/bin/img` (macOS arm64). Source: https://github.com/Roho7/img-tool. Every call prints exactly one JSON object on stdout. Read `ok` to know what happened, and report `output`, `width` and `height` to the user.

## Commands

```sh
img info <in>                       # {"ok":true,"format":"png","width":..,"height":..,"has_alpha":..,"bytes":..}
img <in> -o <out> [flags]           # {"ok":true,"output":..,"format":..,"width":..,"height":..,"ops":[..],"ms":..}
```

| Flag | Value | Effect |
|---|---|---|
| `-o` | path | Required. The extension picks the format. Missing directories are created. |
| `--crop-top/-bottom/-left/-right` | `120` or `10%` | Remove that much from that edge. A percent is of that edge's dimension. |
| `--remove-bg` | | Keep the subject. Everything else becomes transparent. |
| `--width`, `--height` | px | Give one to keep the aspect ratio, or both with `--fit`. |
| `--fit` | `contain` (default), `cover`, `stretch` | `contain` fits inside the box, `cover` fills it and crops the overflow, `stretch` distorts. |
| `--format` | name | Overrides the extension. |
| `--quality` | 1-100 | jpeg, heic, avif. Default 90. |
| `--background` | `RRGGBB` | Fill behind transparency for jpeg and ppm. Default `ffffff`. |

Steps always run in this order, whatever the flag order: crop, remove background, resize, flatten (formats without alpha only), encode. So crop amounts are measured on the input, and `--width`/`--height` give the final size. Do one call per output and chain flags in it. Don't write intermediate files.

## Choosing the output

- A cutout needs alpha. Write `png` or `webp`, never `jpeg`, which flattens onto `--background`. Use `webp` for a large image when speed matters, because full-size PNG encoding is the slowest step.
- Unless the user names a path, write next to the input as `<name>-<what>.<ext>`, for example `shirt-nobg.png`. Never overwrite the input unless asked.
- `gif` refuses photos (more than 256 colors). Use `png` or `webp`.
- Reads png, jpeg, webp, gif, bmp, tiff, tga, qoi, ppm, heic, avif, jp2, psd, icns and jxl, and applies EXIF rotation. Writes the first eleven of those, png through avif.

## Failures

`{"ok":false,"error":{"code":..,"message":..}}` with exit 2 for a bad command line and 1 otherwise. The message names the bad value and the fix. Act on it, don't guess. Codes: `usage`, `read_failed`, `unsupported_format`, `decode_failed`, `crop_out_of_bounds`, `no_subject`, `remove_bg_failed`, `resize_failed`, `encode_failed`, `write_failed`.

## Showing the result

A transparent PNG looks like it has a black or white background in most previews. To check a cutout, composite it on a solid color into a temp file and look at that (`magick cut.png -background '#18202a' -flatten /tmp/check.png`). Give the user the real file and say the composite was only for checking.

## Designs: ads, posters and social posts

Build every composed graphic as an **img doc**, so the user can open it and edit every piece. Never draw one in Pillow or flatten it straight to PNG.

- A doc is a folder (`<name>.ad/`) holding `index.html` and `assets/`. Put it next to the exports the user will want, for example `~/Downloads/<campaign>/<name>.ad/`.
- `index.html` is a full HTML document whose `<body>` holds one `<main id="canvas">`. Give `#canvas` a pixel `width` and `height` (the export size at scale 1), a background, `position:relative` and `overflow:hidden`. Set `#canvas>*{position:absolute}`.
- Make each separate piece its own direct child of `#canvas`, with `data-name` set to what it is (`data-name="Headline"`, `"Tee"`, `"Price"`). Don't nest pieces the user would want to move separately.
- Keep words as live text in an element with a real font loaded through `@font-face` from `assets/`. Never convert words to SVG paths, which the user can't retype. For huge display letters, use text with `font-size`, `line-height:1` and `letter-spacing`, or one element per word.
- Reference images and fonts relatively (`assets/tee.png`). Cut subjects out first with `img <photo> -o <doc>/assets/tee.png --remove-bg`.
- Positions may come from classes or inline style. The editor freezes them to inline style when the user moves something.

```sh
img render <doc> -o <doc>/export/ad.png [--scale 2]   # headless Chrome, 2x by default; .jpg and .webp too
img edit <doc>                                         # opens the live editor in a Chrome app window
```

- **Render** to check your own work. Read the PNG, fix, re-render. Give the user the PNG and the doc path.
- **Open the editor** when the user wants to tweak it, or by default once an ad is done. Run `img edit <doc>` in the background. It prints `{"ok":true,"url":...}`, opens a Chrome app window, autosaves every edit into `index.html`, and exits about 15 s after the window closes.
- **Editing together.** The user's edits land in `index.html`. Read the file again before you change it, so you build on their edits. Your writes show up live in their open editor.
- In the editor the user can drag, resize (Shift for aspect), rotate, snap, double-click to retype, use the inspector for font, size, color, spacing, opacity and SVG fill, reorder or rename or lock or hide layers, undo and redo, duplicate, and delete. Cmd+E exports to `<doc>/export/`.

## Examples

```sh
img photo.jpg -o photo-nobg.png --remove-bg
img photo.png -o thumb.jpg --width 512 --height 512 --fit cover --quality 80
img shot.heic -o shot.jpg
img banner.png -o banner-trim.png --crop-top 40 --crop-bottom 10%
img photo.heic -o hero.webp --crop-left 5% --remove-bg --width 1200
```

If `img` is missing, build it: clone the repo, `export PATH="$HOME/.blood/bin:$PATH"`, then `make install`. Blood installs with `curl -fsSL https://blood-lang.org/install.sh | sh`.
