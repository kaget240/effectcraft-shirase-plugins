# Deep Glow — homemade EffectCraft WASM plug-in

**Status: WORKS.** Built 2026-12-03 against EffectCraft v0.26.0, same
pipeline as the rest of the pack (hand-written WAT → wabt 1.0.42, ABI 1).
Loads, applies and renders in the host. Persistent installation is
blocked in headless CLI sessions (known platform caveat — load per
session with `effect.plugins.load`; a copy is also staged in
`~/.config/effectcraft/Plug-ins/` for the GUI app).

- Comparison image: [`../assets/deepglow.png`](../assets/deepglow.png)
  (original / built-in glow / ours default / ours strong, host-rendered)
- Host test frames, steps and projects: `test/`
  (`beam_*_00000.png`, `steps_beam_*.json`, `beam_zoom.png`,
  `shirase_strip.png`, firefly-frame check `ff_builtin_00000.png`)

## The effect

`shirase.deepglow` — "Deep Glow (homemade)", category Stylize, v0.1.0.
A Deep Glow-style bloom: only the highlights bloom, through a
multi-radius falloff, and the darks stay where they were.

| id | type | default | min | max | meaning |
|---|---|---|---|---|---|
| `threshold` | slider | 0.6 | 0 | 1 | only colour above this blooms |
| `intensity` | slider | 1.0 | 0 | 3 | strength of the added light |
| `radius` | slider | 1.0 | 0.25 | 3 | scales all blur radii |
| `falloff` | slider | 0.5 | 0 | 1 | weight decay between radii (skirt length) |
| `tint` | slider | 0 | 0 | 1 | "White Core": pull bloom colour toward its own luminance |

Method:
1. **Extraction at half res.** Each half pixel averages the per-channel
   excess `max(c − threshold, 0) / (1 − threshold)` of its 2×2 source
   block, computed on un-premultiplied colour (HDR values > 1 count in
   full). Thresholding *before* the average keeps 1-px sparkles
   detectable instead of diluting them under the threshold.
2. **Pyramid.** The extraction is downsampled to quarter and eighth res.
3. **Blur.** Each level gets two iterations of separable box blur
   (≈Gaussian) with radii (in level px, × `radius`): half 2.5, quarter
   3.5, eighth 5 — i.e. ≈5 / 14 / 40 px at full res.
4. **Composite.** Levels are bilinearly upsampled and summed with
   weights (1, decay, decay²), decay = 0.15 + 0.75·falloff, normalised
   by the weight sum, × intensity × 1.35, added in un-premultiplied
   space and re-premultiplied by the source alpha. Alpha untouched.

## Measured behaviour (host renders, beam fixture `test/fixture2.png`)

Red-channel falloff perpendicular to a 2-px red beam (0.02 background):

| distance | before | built-in glow | ours default | ours strong |
|---|---|---|---|---|
| +5 px | 0.063 | **0.600** | 0.180 | 0.275 |
| +10 px | 0.020 | 0.110 | 0.090 | 0.145 |
| +20 px | 0.020 | 0.020 (zero) | 0.039 | 0.059 |
| +40 px | 0.020 | 0.020 (zero) | 0.024 | 0.035 |
| +80 px | 0.020 | 0.020 (zero) | 0.020 | 0.024 |

The built-in dumps most of its energy within ~10 px of the core (it
visibly *fattens* thin lines); ours peaks lower at the core but is still
measurable at 40–80 px where the built-in is exactly background. Dark
corners far from any highlight: 0.0196 → 0.0196 under both (no lift).
On the firefly frame (960×1200, giant near-white card): dark corner
0.0454 → built-in 0.0454, ours 0.0462 — confined in both; the card
itself blooms under both, ours harder (global mean 0.356 → 0.675 vs
built-in 0.422), because most of that frame is above threshold.

Render time at 1280×720: ≈0.8 s/frame inside the EC host (wasmi;
two 30-frame preview renders + project build took 49.7 s vs 2.4 s for
the built-in session), ≈0.3 s in a JIT harness (Node). Fine for stills
and short comps, slow for long renders.

## Why this one (overlap check, 2026-12-03)

Built-ins found by `effect.list` filter "glow":
- **`ec.stylize.glow`** — the AE Glow clone: threshold / radius /
  intensity / A&B colours. Single blur radius: extraction blurred once,
  so the falloff dies at ~1 radius and thin cores fatten (measured
  above). This is the one we differentiate against.
- **`ec.vr.glow`** — VR/stereo variant (luma threshold, radius,
  brightness, tint); also single-radius, and framed for immersive
  layouts.
- CraftPlugins ships a `craft-glow` (Quick Glow equivalent) — also a
  conventional single-pass glow.

Nothing distributed does threshold extraction + multi-radius decaying
falloff. The honest boundary: if you want a quick fat glow on a thin
line, the built-in at defaults actually looks *stronger*; ours wins
when the core must stay defined and the skirt must travel — beams,
sparks, neon, anything shot on near-black.

## Known weaknesses

- **Bright flat art blooms wholesale at defaults.** On the cookie
  Shirase cut (near-white baked background), threshold 0.6 extracts the
  whole background: face washes out, the hat goes yellow (see
  `test/shirase_strip.png`, middle). At threshold 0.92 / intensity 1.2
  it becomes a controlled sheen on hair and hat highlights (right
  panel). Luminance-threshold glow on white-background images is
  inherently like this — the built-in has the same disease — but our
  defaults are tuned for dark scenes, not for stills like this.
- Box-blur pyramid, not a true Gaussian / physical falloff; at radius 3
  the skirt can show faint level steps on very smooth gradients.
- Extraction happens at half res, so the tightest radius is ~5 px at
  full res — sub-5-px glows are softer than a full-res pass would give.
- No time dependence (glow is per-frame static by design).
