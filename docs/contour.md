# Contour Field — homemade EffectCraft WASM plug-in

**Status: WORKS.** Built 2026-12-03 against EffectCraft v0.26.0, same
pipeline as `shirase.rgbsplit` (hand-written WAT → wabt 1.0.42). Loads,
applies and renders in the host; contour spacing/width/falloff behave as
specified. Persistent installation is blocked in headless CLI sessions
(known platform caveat — load per session with `effect.plugins.load`,
or use the GUI app's Plug-ins folder).

- Comparison image: [`../assets/contour.png`](../assets/contour.png)
  (before / defaults / spacing 20 + width 2 + falloff off, CLI-rendered)
- Host test frames + steps + project: `test/`

## The effect

`shirase.contour` — "Contour Field (homemade)", category Stylize, v0.1.0.
Builds a **signed distance field** to the luminance-threshold boundary
and draws evenly spaced iso-contour lines from it — topographic /
blueprint ripples that expand around shapes and type, merge smoothly
where shapes approach, and keep mathematically even spacing and width
where a blur + posterize chain would wobble.

| id | type | default | min | max | meaning |
|---|---|---|---|---|---|
| `threshold` | slider | 0.5 | 0 | 1 | luminance below this = object |
| `spacing` | slider | 10 | 2 | 60 | px between contour lines |
| `width` | slider | 1.2 | 0.2 | 6 | line width, px |
| `falloff` | slider | 60 | 0 | 300 | max \|distance\| drawn; 0 = unlimited |
| `phase` | slider | 0 | 0 | 60 | distance offset — animate to make ripples travel |

Method: mask = lum < threshold; two two-pass chamfer distance transforms
(weights 1 / √2) — distance-to-object and distance-to-background —
combined into a signed field d (negative inside). A pixel is inked when
`frac((d + phase) / spacing)` comes within `width` of a multiple of
`spacing` (0.5 px AA ramp). Interior base is 0.88 gray, exterior white,
alpha preserved. Scratch (after the host block): luminance f32/px + the
two distance fields.

Known approximation: chamfer distances are near-exact for axis moves and
within a few percent on diagonals — invisible at these line widths, but
it is not a true Euclidean DT.

## Why this one (overlap check, 2026-12-03)

Checked against the official `examples/plugins/` (posterize-bands only),
the official catalog repo (not publicly reachable — 404), all 308
built-ins in `docs/effects.md`, and CraftPlugins' 10 shipped plug-ins.
Nothing distributed computes a distance field or draws iso-contours
(nearest built-in, "Find Edges", is a gradient edge detector — different
output). This plug-in replaced the original "pixel sort" candidate,
which CraftPlugins already ships as `craft-pixel-sort`.
