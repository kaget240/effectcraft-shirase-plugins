# Light Leak — homemade EffectCraft WASM plug-in

**Status: WORKS.** Built 2026-12-03 against EffectCraft v0.26.0, same
pipeline as `shirase.rgbsplit` (hand-written WAT → wabt 1.0.42). Loads,
applies and renders in the host; warm edge leaks are unmistakable and
scale with the parameters. Persistent installation is blocked in
headless CLI sessions (known platform caveat — load per session with
`effect.plugins.load`, or use the GUI app's Plug-ins folder).

- Comparison image: [`../assets/lightleak.png`](../assets/lightleak.png)
  (before / defaults / intensity 1.8 + warmth 1.0, host-rendered)
- Host test frames + steps + project: `test/` (`before_00000.png`,
  `after_default_00000.png`, `after_setting2_00000.png`, `steps.json`,
  `test.ecproj`); bright-image check: `test/leak_on_shirase_00000.png`
  (via `steps_shirase.json`); standalone frames: `test/scene_leak_*.png`

## The effect

`shirase.lightleak` — "Light Leak (homemade)", category Stylize, v0.1.0.
Three large soft warm blobs anchored *outside* the frame (left edge,
top-right corner, bottom edge) drift slowly and are screen-blended over
the image. The sample position is domain-warped by two low-frequency
sines, so the falloff edge is irregular, not a clean ellipse. Blob paths
are sinusoids on a 12 s master loop at speed 1 (angular speeds are
multiples of 2π/12 × speed).

| id | type | default | min | max | meaning |
|---|---|---|---|---|---|
| `intensity` | slider | 0.8 | 0 | 2 | leak strength (screen blend) |
| `size` | slider | 1.0 | 0.3 | 2.5 | blob radius scale |
| `speed` | slider | 0.5 | 0 | 3 | drift speed multiplier |
| `warmth` | slider | 0.5 | 0 | 1 | 0 = deep red-orange, 1 = golden yellow |
| `seed` | slider | 1 | 0 | 100 | picks phases and radii |

Per-blob colour: R = 1, G = 0.20 + 0.40·warmth, B = 0.04 + 0.14·warmth,
with per-blob tints (corner blob more golden, bottom blob deeper red).
Composite is a true screen blend on un-premultiplied colour.

## Why this one (overlap check, 2026-12-03)

Checked via the host's `effect.list`: no built-in light leak exists
(filters leak/damage return nothing). The nearest built-in,
`ec.stylize.ccburnfilm` (Film Burn), is a *projector burn event* — one
growing burn hole around a centre point, driven by a single Burn
amount — not a persistent, gentle, edge-anchored leak that sits over a
whole shot. CraftPlugins' 10 shipped plug-ins contain no light leak
(their Anamorphic Flare is a lens-flare streak, a different look).

## Verification

- Standalone (Node harness): default vs intensity 1.8/warmth 1.0 on a
  mid-tone scene — leak clearly stronger and visibly more golden.
- Host (CLI): before vs default mean |Δ| = 14.75 / 255 on the scene.
- Time: module-level t=0 vs t=3 differ (mean |Δ| = 0.087 in 0..1 float)
  — the drift works. NOTE: the 0.26.0 preview renderer
  (`render.saveCurrentPreview`) evaluates plug-ins at a fixed time —
  all 30 frames of a 1 s comp came out identical — so drift could not
  be verified through host preview frames.

## Honest weaknesses

- On bright images the leak can only act where the image is dark
  (screen blend over white is a no-op). On the cookie Shirase cut at
  defaults, the bottom blob (radius scales with frame *height*, so it
  is huge on a 726×1157 still) washes the whole lower half orange over
  her dark uniform and cape while the white background and her face
  stay almost clean. It reads as a leak, but for bright stills expect
  to dial intensity down to ~0.4–0.5.
- The test scene's own pale radial highlight merges with the left blob
  into one bright area; on real footage the same will happen around
  windows — arguably authentic, but the blob is not separately visible
  there.
