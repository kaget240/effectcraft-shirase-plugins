# Cross-Hatch — homemade EffectCraft WASM plug-in

**Status: WORKS.** Built 2026-12-03 against EffectCraft v0.26.0, same
pipeline as `shirase.rgbsplit` (hand-written WAT → wabt 1.0.42). Loads,
applies and renders in the host; line density/width follow luminance and
scale with the parameters. Persistent installation is blocked in headless
CLI sessions (known platform caveat — load per session with
`effect.plugins.load`, or use the GUI app's Plug-ins folder).

- Comparison image: [`../assets/hatch.png`](../assets/hatch.png)
  (before / defaults / pitch 16 + cross off, all rendered by the CLI host)
- Host test frames + steps + project: `test/` (`before_00000.png`,
  `after_default_00000.png`, `after_setting2_00000.png`, `steps.json`,
  `test.ecproj`)

## The effect

`shirase.hatch` — "Cross-Hatch (homemade)", category Stylize, v0.1.0.
Monochrome print texture: a line screen whose ink lines widen as the
image darkens; in the shadows a second screen at angle + 90° joins in
(classic cross-hatching). Output is pure black/white by design.

| id | type | default | min | max | meaning |
|---|---|---|---|---|---|
| `angle` | slider | 45 | 0 | 180 | screen angle, degrees |
| `pitch` | slider | 8 | 2 | 40 | line spacing, px |
| `cross` | slider | 1 | 0 | 1 | ≥ 0.5 enables the second direction |
| `contrast` | slider | 1.0 | 0.2 | 3 | luminance remap around 0.5 |
| `invert` | slider | 0 | 0 | 1 | ≥ 0.5 swaps ink and paper |

Per pixel (in place, no scratch): luminance (un-premultiplied) →
contrast → direction-1 coverage `t1 = clamp((0.85 − lum)/0.85)` with line
half-width `0.5 · pitch · t1`, anti-aliased by a 0.75 px ramp; direction 2
uses `t2 = clamp((0.55 − lum)/0.55)`. Ink = max of the two coverages.

Implementation note: core WASM has no trig, so the angle's sin/cos come
from a small hand-rolled Taylor sine in the module (range-reduced,
error ~4e-6 — ample for an angle parameter).

## Why this one (overlap check, 2026-12-03)

Checked against the official `examples/plugins/` (posterize-bands only),
the official catalog repo (not publicly reachable — 404), all 308
built-ins in `docs/effects.md`, and CraftPlugins' 10 shipped plug-ins.
No distributed plug-in and no built-in does luminance-driven hatching
(nearest built-in is the *Generate* pattern "Woven Threads", which is not
image-driven). The original pack candidate "dithering" was dropped
because CraftPlugins' `craft-halftone-dither` already ships Bayer
ordered dithering.
