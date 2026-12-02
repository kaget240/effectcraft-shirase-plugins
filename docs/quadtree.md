# Quadtree Grid — homemade EffectCraft WASM plug-in

**Status: WORKS.** Built 2026-12-03 against EffectCraft v0.26.0, same
pipeline as `shirase.rgbsplit` (hand-written WAT → wabt 1.0.42). Loads,
applies and renders in the host; subdivision depth follows image detail
and the parameters. Persistent installation is blocked in headless CLI
sessions (known platform caveat — load per session with
`effect.plugins.load`, or use the GUI app's Plug-ins folder).

- Comparison image: [`../assets/quadtree.png`](../assets/quadtree.png)
  (before / defaults / sensitivity 0.25 + min cell 16 + border 2, CLI-rendered)
- Host test frames + steps + project: `test/`

## The effect

`shirase.quadtree` — "Quadtree Grid (homemade)", category Stylize,
v0.1.0. Recursive subdivision driven by the image itself: a rectangle
whose luminance range is under the sensitivity is a leaf; anything
busier splits into four. Flat areas stay as a few large blocks while
edges, type and texture break into fine cells — the "analysis UI" grid
that a uniform Mosaic cannot produce.

| id | type | default | min | max | meaning |
|---|---|---|---|---|---|
| `sensitivity` | slider | 0.1 | 0 | 0.6 | luminance range tolerated in a leaf |
| `min_cell` | slider | 8 | 2 | 64 | smallest cell size, px |
| `border` | slider | 1 | 0 | 4 | cell border width, px (0 = none) |
| `mode` | slider | 0 | 0 | 1 | 0 = fill cells with average colour; 1 = keep original, borders only |

Method: the frame is copied to scratch after the host block
(un-premultiplied, straight RGB clamped to 0..1), a recursive WAT
function scans each rectangle's min/max luminance and channel sums,
fills leaves in the frame with the average colour (re-premultiplied by
the average alpha) and paints black cell borders. Recursion depth is
log2(size / min_cell) ≈ 8 at test sizes; cost is one full scan per
subdivision level.

Known limit: the 0..1 clamp means HDR (> 1) content is analysed and
filled at clipped values in this version.

## Why this one (overlap check, 2026-12-03)

Checked against the official `examples/plugins/` (posterize-bands only),
the official catalog repo (not publicly reachable — 404), all 308
built-ins in `docs/effects.md`, and CraftPlugins' 10 shipped plug-ins.
No distributed plug-in does adaptive subdivision; the nearest built-in,
"Mosaic", uses a uniform block size and does not adapt to content. This
plug-in replaced the original "dithering" candidate, which
CraftPlugins already ships (Bayer modes) as `craft-halftone-dither`.
