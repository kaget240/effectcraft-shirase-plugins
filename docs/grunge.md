# Grunge — homemade EffectCraft WASM plug-in

**Status: WORKS.** Built 2026-12-03 against EffectCraft v0.26.0, same
pipeline as `shirase.rgbsplit` (hand-written WAT → wabt 1.0.42). Loads,
applies and renders in the host; film damage over the flat Shirase art
is unmistakable and scales with the parameters. Persistent installation
is blocked in headless CLI sessions (known platform caveat — load per
session with `effect.plugins.load`, or use the GUI app's Plug-ins
folder).

- Comparison image: [`../assets/grunge.png`](../assets/grunge.png)
  (before / defaults / amount 1.6 + scratches 1 + dust 1 + vignette 0.8,
  host-rendered on the cookie Shirase cut)
- Host test frames + steps + project: `test/` (`before_00000.png`,
  `after_default_00000.png`, `after_setting2_00000.png`, `steps.json`,
  `test.ecproj`); standalone frames: `test/shirase_grunge_*.png`

## The effect

`shirase.grunge` — "Grunge (homemade)", category Stylize, v0.1.0.
Seeded **photographic film** damage, generated in three passes:

1. Main pass per pixel: vignette (smoothstep on normalised radius) and
   a ±4%·amount brightness flicker, then monochrome grain added with
   strength falling off in the highlights (photographic behaviour).
2. Scratch pass: up to 14 vertical scratches (seeded column, width
   0.6–1.9 px, 65% bright / 35% dark, some partial-height) with a
   spatial gate weave (±~1 px sine along y) and slow alpha modulation.
3. Dust pass: up to 240 seeded specks (mostly 0.7–2.3 px, 8% larger
   blotches; 70% bright / 30% dark) with soft disc falloff.

Everything is a deterministic function of `seed` — except grain and
flicker, which are indexed by frame (`floor(time·24)`). Scratches and
dust are **static across time** (damage sits on the print; it does not
dance), which is also what separates this from video-style damage.

| id | type | default | min | max | meaning |
|---|---|---|---|---|---|
| `amount` | slider | 1.0 | 0 | 2 | master multiplier for everything |
| `grain` | slider | 0.5 | 0 | 1 | animated fine grain |
| `scratches` | slider | 0.6 | 0 | 1 | scratch count/density (max 14) |
| `dust` | slider | 0.5 | 0 | 1 | dust speck count (max 240) |
| `vignette` | slider | 0.4 | 0 | 1 | edge darkening |
| `seed` | slider | 7 | 0 | 100 | damage layout seed |

## Why this one (overlap check, 2026-12-03)

Checked via the host's `effect.list` with param inspection:

- `ec.noise.dustscratches` ("Dust & Scratches") sounds like a direct
  hit but is **not**: its only parameters are Radius / Threshold /
  Operate On Alpha — it is the classic defect-*removal* filter
  (Photoshop-style), the opposite direction. No built-in *generates*
  film scratches or dust.
- Grain alone is covered (`ec.noise.addgrain`, full-featured) and
  vignette alone is covered (`ec.stylize.ccvignette`) — so this
  plug-in justifies itself only as the *bundle*: scratches + dust +
  flicker + grain + vignette from one seed in one pass, which no
  built-in offers.
- CraftPlugins' `craft-vhs-glitch` is **video** damage (tracking
  bands, scanlines, chroma bleed, time-dancing). This is
  **photographic** damage (emulsion scratches, print dust, gate
  vignette) with a static layout — different mechanism, different look.

## Verification

- Standalone (Node harness) and host (CLI) renders agree. Host:
  before vs default mean |Δ| = 25.45 / 255 on the Shirase cut; the
  heavy setting (amount 1.6, scratches/dust 1, vignette 0.8) is
  dramatically more damaged — dense grain, full-height bright
  scratches, strong corner falloff, white specks on her dark uniform.
- Time behaviour, module level: t=0 vs t=0.5 differ (mean |Δ| = 0.062,
  grain + flicker) while the column-brightness profile correlation
  stays 0.9998 — the scratch/dust layout is fixed, as designed.
  NOTE: the 0.26.0 preview renderer evaluates plug-ins at a fixed
  time (all 30 frames of a 1 s comp identical), so this was verified
  at module level, not through host preview frames.
- Render cost is low: ~0.2 s per 726×1157 frame in the Node harness
  (scratches/dust are stamped as separate small passes, not per-pixel
  searches).

## Honest weaknesses

- Scratches run over faces at heavy settings — authentic for damaged
  film, but there is no face/subject protection.
- Grain is monochrome only; colour (dye-layer) grain is not modelled.
- The vignette is a plain centred radial — no gate-shape (rounded
  rectangle) masking.
