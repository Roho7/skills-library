---
name: img
description: Edit image files with the local `img` CLI. It removes a subject's background, converts between formats (png, jpeg, webp, heic, avif, tiff, gif, bmp and more), resizes and crops. Use whenever the user asks to cut out, remove or clear a background, make an image transparent, convert, resize, scale, make a thumbnail, crop or trim an image, or check an image's size or format. Prefer it over ImageMagick, sips, Pillow or a hand-written script.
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

## Examples

```sh
img photo.jpg -o photo-nobg.png --remove-bg
img photo.png -o thumb.jpg --width 512 --height 512 --fit cover --quality 80
img shot.heic -o shot.jpg
img banner.png -o banner-trim.png --crop-top 40 --crop-bottom 10%
img photo.heic -o hero.webp --crop-left 5% --remove-bg --width 1200
```

If `img` is missing, build it: clone the repo, `export PATH="$HOME/.blood/bin:$PATH"`, then `make install`. Blood installs with `curl -fsSL https://blood-lang.org/install.sh | sh`.
