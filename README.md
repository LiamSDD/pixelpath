# pixelpath

**Renders SVG to crisp, transparent PNGs with only the Python standard library.**

<a href="https://github.com/LiamSDD/LiamSDD/blob/main/assets/demos/pixelpath-demo.mp4"><img src="https://raw.githubusercontent.com/LiamSDD/LiamSDD/main/assets/demos/pixelpath-loop.gif" alt="pixelpath demo: SVG icons rendered to transparent PNGs with no dependencies" width="100%"></a>

[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-3776ab.svg)](https://www.python.org/) [![Dependencies: 0](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](pyproject.toml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![Tests: 275 passing](https://img.shields.io/badge/tests-275%20passing-brightgreen.svg)](tests)

## Why

- **No system libraries.** No Cairo, librsvg, Pillow, ImageMagick or headless browser; only `zlib`, `struct`, `math` and `xml.etree`.
- **Runs anywhere CPython 3.9+ runs:** CI runners, AWS Lambda, slim containers, locked-down machines, Pyodide.
- **Transparent, anti-aliased output:** straight-alpha RGBA PNGs for web pages, READMEs and app bundles.
- **Safe XML.** `<!DOCTYPE` and `<!ENTITY` are refused before parsing, which blocks XXE and "billion laughs".
- **Bounded output:** at most 16384 pixels per side and 100 megapixels; larger requests raise `SVGError`.

## Quick start

```bash
pip install git+https://github.com/LiamSDD/pixelpath
pixelpath logo.svg -o logo.png                    # intrinsic size
pixelpath logo.svg -o logo@512.png --width 512    # height follows aspect ratio
```

[Watch the demo](https://github.com/LiamSDD/LiamSDD/blob/main/assets/demos/pixelpath-demo.mp4) · [Examples](examples) · [Supported SVG features](#supported-svg-features) · [Python API](#python-api)

## Showcase

Rendered by pixelpath from the SVGs in [`examples/`](examples) at `--scale 2`.

| Key-lock mark | Badge | Even-odd ring |
| :---: | :---: | :---: |
| ![Key-lock mark](docs/keylock.png) | ![Badge](docs/badge.png) | ![Even-odd ring](docs/ring.png) |
| [`keylock.svg`](examples/keylock.svg): rounded rect, stroked arc shackle, keyhole | [`badge.svg`](examples/badge.svg): rounded rects, circle, arc stroke, group transform, fill-opacity | [`ring.svg`](examples/ring.svg): `fill-rule="evenodd"` concentric arcs, transformed self-intersecting star |

## Command line

```bash
pixelpath logo.svg -o logo.png                    # intrinsic size
pixelpath logo.svg -o logo@512.png --width 512    # height follows aspect ratio
pixelpath logo.svg -o logo@2x.png --scale 2
pixelpath logo.svg -o logo-white.png --background white
python -m pixelpath logo.svg -o logo.png          # same thing, no console script needed
```

- `--width`, `--height` and `--scale` are mutually exclusive.
- Without `-o`, the PNG is written next to the input with a `.png` suffix.
- Exit status is `0` on success and `1` on an error, printed to stderr.

## Python API

```python
from pixelpath import Canvas, render_svg

render_svg("logo.svg", width=256).save("logo.png")

png_bytes = render_svg('<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 10 10">'
                       '<circle cx="5" cy="5" r="4" fill="#4f46e5"/></svg>', scale=8).to_png_bytes()

canvas = Canvas(200, 120)
canvas.fill_rect(4, 4, 192, 112, "#4f46e5", rx=18)
canvas.fill_circle(60, 60, 34, "#eef2ff")
canvas.fill_path("M20 20 H80 V80 H20 Z M35 35 H65 V65 H35 Z", "#e11d48", fill_rule="evenodd",
                 transform="translate(100 10) scale(0.9)")
canvas.stroke_path("M46 60 l10 10 l18 -20", "#16a34a", width=7)
canvas.save("drawing.png")
```

| Function / method | Purpose |
| --- | --- |
| `render_svg(source, width=None, height=None, scale=None, background=None)` | Render SVG text, bytes or a file path into a `Canvas`. |
| `Canvas(width, height, background=None)` | Blank RGBA canvas, transparent unless a background colour is given. |
| `fill_path(d, color, opacity=1, fill_rule="nonzero", transform=None)` | Fill SVG path data (string or parsed commands). |
| `fill_rect(x, y, w, h, color, rx=0, ry=None, opacity=1, transform=None)` | Filled, optionally rounded, rectangle. |
| `fill_circle(cx, cy, r, color, ...)` / `fill_ellipse(cx, cy, rx, ry, color, ...)` | Filled circle or ellipse. |
| `fill_polygon(points, color, opacity=1, fill_rule="nonzero", transform=None)` | Filled polygon from `(x, y)` pairs. |
| `stroke_path(d, color, width, opacity=1, transform=None, *, linecap="round", linejoin="round", miterlimit=4)` | Stroke path data. `linecap` is `butt`, `round` or `square`; `linejoin` is `miter`, `round` or `bevel`; miter joins longer than `miterlimit` times the stroke width fall back to bevel. |
| `get_pixel(x, y)`, `to_rgba_bytes()`, `to_png_bytes()`, `save(path)` | Read pixels or export. |
| `parse_path(d)` | Parse path data into absolute `M`, `L`, `C`, `Q`, `A`, `Z` commands. |

- **Stroke defaults differ.** `Canvas.stroke_path` keeps round caps and joins, so existing code renders unchanged. `render_svg` follows the SVG spec: `butt` caps, `miter` joins, miter limit 4, unless the document sets `stroke-linecap`, `stroke-linejoin` or `stroke-miterlimit`.
- **Colours:** any string listed under [Supported SVG features](#supported-svg-features), or an `(r, g, b)` / `(r, g, b, alpha)` tuple with channels 0-255 and alpha 0-1.
- **Transforms:** an SVG transform string or a `pixelpath.Matrix`.

## Supported SVG features

| Area | Supported |
| --- | --- |
| Document | `<svg>` with `width`, `height` (`px`, `pt`, `pc`, `mm`, `cm`, `in`, `em`, `ex`), `viewBox`; `preserveAspectRatio="xMidYMid meet"` behaviour; default size 300x150 |
| Structure | Nested `<g>` (also `<a>`, `<switch>` and nested `<svg>` treated as groups) |
| References | `<use>` with `href` or `xlink:href` pointing at any element by `#id`, including elements inside `<defs>`; `x`/`y` translation, the `<use>` element's `transform`, `opacity` and presentation attributes inherited by the referenced content; `<symbol>` with `viewBox` scaled to the `<use>` `width`/`height` (default 100%) using `xMidYMid meet`; nesting limited to 32 levels and 10,000 expanded elements, circular references raise `SVGError` |
| Shapes | `path`, `rect` (with `rx`/`ry`), `circle`, `ellipse`, `polygon`, `polyline`, `line` |
| Path data | `M L H V C S Q T A Z` absolute and relative, implicit repeats, compact numbers (`1.5.5`, `-1-2`, `1e-3`), unseparated arc flags, S/T reflection |
| Transforms | `matrix`, `translate`, `scale`, `rotate` (with optional centre), `skewX`, `skewY`, lists of any length |
| Fill | `fill`, `fill-opacity`, `fill-rule` (`nonzero`, `evenodd`), inherited through groups |
| Stroke | `stroke`, `stroke-width`, `stroke-opacity` on every shape; `stroke-linecap` (`butt`, `round`, `square`), `stroke-linejoin` (`miter`, `round`, `bevel`) and `stroke-miterlimit`, with the SVG defaults `butt`, `miter` and `4` |
| Opacity | `opacity` on groups and shapes, `display="none"`, `visibility="hidden"` |
| Styling | Presentation attributes and inline `style="..."` declarations |
| Colours | `#rgb`, `#rgba`, `#rrggbb`, `#rrggbbaa`, `rgb()`, `rgba()` (numbers or percentages, comma or space syntax), `hsl()`, `hsla()` (hue in degrees with optional `deg`, percentage saturation and lightness, e.g. `hsl(210 100% 50% / 50%)`), `none`, `transparent`, `currentColor`, the 16 basic CSS names (plus `grey`, `cyan`, `magenta`) |
| Paint fallback | `fill="url(#gradient) blue"` uses the fallback colour |
| Units | Percentages on shape geometry resolve against the `viewBox` |

<details>
<summary><b>Not supported, and known approximations</b></summary>

These are skipped without raising, so documents that use them still render everything else:

- Gradients (`linearGradient`, `radialGradient`) and patterns; a `url(...)` paint without a fallback colour paints nothing
- `<text>`, fonts, `<image>`, `<foreignObject>`
- Filters, masks, clip paths, markers
- `<use>` references to external files (`href="other.svg#id"`) and missing ids; symbol clipping to its viewport, `preserveAspectRatio` on `<symbol>`, and `width`/`height` on a `<use>` that references a nested `<svg>`
- Rendering `<defs>` or `<symbol>` content directly (only through `<use>`, as in SVG)
- `<style>` sheets and CSS selectors (inline `style` attributes are supported)
- `stroke-dasharray`, `stroke-dashoffset`; the SVG 2 joins `miter-clip` and `arcs` (ignored, so the inherited join is used)
- `preserveAspectRatio` values other than `xMidYMid meet`
- Named colours beyond the basic set; unknown colour values are ignored, as if the attribute were absent

Approximations: group `opacity` is multiplied into each child rather than composited as an isolated layer, and stroke width under a non-uniform transform uses the square root of the transform's area scale.

</details>

## How it works

```
SVG text ─▶ parse ─▶ flatten ─▶ scanline coverage ─▶ composite ─▶ PNG
```

A few hundred lines per stage, each tested and usable on its own.

<details>
<summary><b>Each stage in detail</b></summary>

1. **Parse.** The document is screened for `<!DOCTYPE`/`<!ENTITY` (both textually and with an expat pre-pass that rejects any doctype or entity declaration in any encoding), then parsed with `xml.etree`. Path data is tokenised by a hand-written scanner and normalised to absolute `M`, `L`, `C`, `Q`, `A` and `Z` commands.
2. **Flatten.** Control points are transformed to device space (affine maps preserve Bezier curves), then curves are split into line segments. The segment count per curve is derived from the curve's second differences so the polyline never deviates more than 0.05 px from the true curve. Arcs go through the SVG implementation-notes endpoint-to-centre conversion and become at most quarter-turn cubic segments.
3. **Scanline coverage.** Each pixel row is sampled with 16 sub-scanlines. On every sub-scanline the edge crossings are sorted and walked with a winding counter, so `nonzero` and `evenodd` are exact for holes and self-intersections. Horizontal coverage within a span is computed analytically, giving smooth anti-aliasing in both directions with a prefix-sum accumulation per row.
4. **Composite.** Coverage multiplies the paint alpha, and the result is blended source-over in straight (non-premultiplied) alpha on a floating-point buffer. Strokes are built from quads per segment plus join polygons (miter, bevel or circle) and caps (square or circle), filled in one `nonzero` pass so overlaps never double-blend.
5. **PNG.** A minimal encoder writes the signature, `IHDR`, a zlib-compressed `IDAT` and `IEND`, each with its CRC-32.

</details>

## Performance

Measured with [`bench.py`](bench.py) on an Apple M3 laptop with CPython 3.9.6:

| Workload | Time |
| --- | --- |
| 512x512 scene: rounded rect, three curved fills (one even-odd), a thick quadratic stroke, render + PNG encode | 0.30 s (best of 5) |
| `examples/keylock.svg` at 512 px wide | 0.21 s |
| `examples/badge.svg` at 512 px wide | 0.17 s |
| `examples/ring.svg` at 512 px wide | 0.17 s |

Cost grows with covered pixels and edges. pixelpath is built for icons, logos and diagrams, not huge or very dense illustrations.

## Development

```bash
git clone https://github.com/LiamSDD/pixelpath
cd pixelpath
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
python3 -m pytest -q      # 275 tests
python3 bench.py
```

Tests cover path-parser edge cases, arc conversion, coverage accuracy (a filled square's total coverage equals its area within 0.5%), fill rules, PNG validity and CRCs, transforms, colour parsing, XXE refusal, the CLI end to end and a golden logo render with exact pixel colours. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Security

Report vulnerabilities privately; see [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE) © 2026 LiamSDD
