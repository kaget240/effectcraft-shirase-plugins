# EffectCraft Shirase Plugins (v0.1.0)

A collection of 7 homemade WebAssembly (WASM, API v1) video-effect plugins for [EffectCraft](https://github.com/storytold/effectcraft), built and verified against **EffectCraft v0.26.0**.

EffectCraft（v0.26.0 検証済み）向けの自作 WebAssembly（WASM / API v1）エフェクトプラグイン 7 本セットです。

---

## Included Plugins / 収録プラグイン一覧

All plugins live under the **Stylize** category (`author: Shirase`, `version: 0.1.0`). Each `.wasm` binary embeds its own JSON manifest, so **only the `.wasm` files are needed to run them**.

| Plugin | ID | File | Overview / 概要 | Technical Doc |
|---|---|---|---|---|
| **RGB Split** | `shirase.rgbsplit` | [`rgbsplit.wasm`](plugins/rgbsplit.wasm) | Horizontal chromatic aberration (R/B channel shift) / 横方向の色収差（R/Bチャンネルずらし） | [docs/rgbsplit.md](docs/rgbsplit.md) |
| **Quadtree Grid** | `shirase.quadtree` | [`quadtree.wasm`](plugins/quadtree.wasm) | Adaptive quadtree subdivision grid / 輝度差に応じた四分木アダプティブ分割グリッド | [docs/quadtree.md](docs/quadtree.md) |
| **Contour Field** | `shirase.contour` | [`contour.wasm`](plugins/contour.wasm) | Signed distance field iso-contour ripples / 符号付き距離場による等高線リップル | [docs/contour.md](docs/contour.md) |
| **Cross-Hatch** | `shirase.hatch` | [`hatch.wasm`](plugins/hatch.wasm) | Luminance-driven monochrome cross-hatching / 輝度連動のモノクロ線画・クロスハッチング | [docs/hatch.md](docs/hatch.md) |
| **Light Leak** | `shirase.lightleak` | [`lightleak.wasm`](plugins/lightleak.wasm) | Procedural edge-anchored film light leaks / 画面外周から漂うプロシージャル・ライトリーク | [docs/lightleak.md](docs/lightleak.md) |
| **Grunge** | `shirase.grunge` | [`grunge.wasm`](plugins/grunge.wasm) | Seeded photographic film grain, scratches, dust & vignette / シード固定のフィルム粒子・傷・埃・ビネット | [docs/grunge.md](docs/grunge.md) |
| **Deep Glow** | `shirase.deepglow` | [`deepglow.wasm`](plugins/deepglow.wasm) | Thresholded 3-level multi-radius bloom / 閾値抽出＋3段ピラミッド減衰のディープグロー | [docs/deepglow.md](docs/deepglow.md) |

---

## Installation / 導入手順

### GUI App (Recommended / 通常利用)
1. Download `shirase-plugins-v0.1.0.zip` from **Releases** (or download individual `.wasm` files from [`plugins/`](plugins/)).
2. Extract and copy the `.wasm` files into EffectCraft's **Plug-ins** folder (located next to EffectCraft's settings directory, e.g., `~/.config/effectcraft/Plug-ins/` on Linux).
3. Restart EffectCraft. The effects will appear under the **Stylize** category.

1. **Releases** から `shirase-plugins-v0.1.0.zip` をダウンロードします（個別利用の場合は [`plugins/`](plugins/) から必要な `.wasm` のみ取得してください）。
2. 解凍した `.wasm` ファイルを EffectCraft の **Plug-ins** フォルダに配置します（マニフェストは `.wasm` に内蔵されているため JSON の配置は不要です）。
3. EffectCraft を再起動すると、**Stylize** カテゴリ内にプラグインが表示されます。

### Headless CLI (`effectcraft-cli`)
In EffectCraft v0.26.0 headless CLI sessions, persistent plug-in auto-loading is not active. Load each `.wasm` explicitly per session via `effect.plugins.load`:

ヘッドレス CLI セッション（v0.26.0）では Plug-ins フォルダの自動読み込みが行われないため、セッションごとに `effect.plugins.load` で明示的に読み込んでください。

```json
{"cmd": "effect.plugins.load", "path": "/path/to/plugins/deepglow.wasm"}
{"cmd": "effect.apply", "effect": "shirase.deepglow", "layers": ["LayerName"]}
```

> **Note on time-animated plugins (`lightleak`, `grunge`) in v0.26.0 CLI preview:** `render.saveCurrentPreview` evaluates plugins at a fixed time in v0.26.0, whereas time progression (`time` parameter) is verified at the WASM module level.

---

## Showcase & Parameters / 作例とパラメータ

### 1. RGB Split (`shirase.rgbsplit`)
Chromatic aberration that shifts R to `x - amount` and B to `x + amount` in place while keeping G and A unchanged.  
G・Aチャンネルを保ったまま、Rを左・Bを右にずらして色収差を作ります。

<p align="center">
  <img src="assets/rgbsplit.png" alt="RGB Split sample" width="320">
</p>

| Param ID | Name | Default | Range | Description |
|---|---|---:|---:|---|
| `amount` | Amount | `6` | `0` – `50` | Horizontal channel shift in buffer pixels / ずらし幅（px） |

---

### 2. Quadtree Grid (`shirase.quadtree`)
Adaptive quadtree subdivision driven by local luminance variance: flat areas remain large blocks while edges and details split into fine cells.  
画像の輝度差に応じて領域を四分木分割します。背景などの平坦部は大きく残り、輪郭やディテール部分だけが細かく割れる解析UI風のモザイクになります。

<p align="center">
  <img src="assets/quadtree.png" alt="Quadtree Grid sample" width="320">
</p>

| Param ID | Name | Default | Range | Description |
|---|---|---:|---:|---|
| `sensitivity` | Sensitivity | `0.1` | `0` – `0.6` | Luminance range tolerated in a leaf cell / 分割を止める輝度差の閾値 |
| `min_cell` | Min Cell | `8` | `2` – `64` | Minimum cell size (px) / 最小セルサイズ（px） |
| `border` | Border | `1` | `0` – `4` | Cell border width (px, `0` = none) / 枠線の太さ（px） |
| `mode` | Mode | `0` | `0` – `1` | `0`: average colour fill / 平均色塗り, `1`: original image + borders only / 元画像＋枠線のみ |

---

### 3. Contour Field (`shirase.contour`)
Computes a signed distance field to the luminance threshold boundary and draws evenly spaced iso-contour lines inside and outside shapes. Animating `phase` ripples the contours outward.  
輝度閾値の境界から符号付き距離場を計算し、形状の内外へ等間隔の等高線を描画します。`phase` を動かすと波紋のように広がります。

<p align="center">
  <img src="assets/contour.png" alt="Contour Field sample" width="320">
</p>

| Param ID | Name | Default | Range | Description |
|---|---|---:|---:|---|
| `threshold` | Threshold | `0.5` | `0` – `1` | Luminance boundary / オブジェクト判定の輝度閾値 |
| `spacing` | Spacing | `10` | `2` – `60` | Distance between contour lines (px) / 等高線の間隔（px） |
| `width` | Width | `1.2` | `0.2` – `6` | Contour line width (px) / 線の太さ（px） |
| `falloff` | Falloff | `60` | `0` – `300` | Max distance drawn (`0` = unlimited) / 描画する最大距離（`0` で無制限） |
| `phase` | Phase | `0` | `0` – `60` | Distance offset for ripple animation / 波紋アニメーション用の位相オフセット |

---

### 4. Cross-Hatch (`shirase.hatch`)
Monochrome print-style line screen whose ink lines widen as luminance drops, adding an orthogonal cross direction in deeper shadows.  
暗さに応じて線の太さが変わるモノクロ印刷調ハッチングです。シャドウ部には90度交差する2本目の線が重なります。

<p align="center">
  <img src="assets/hatch.png" alt="Cross-Hatch sample" width="320">
</p>

| Param ID | Name | Default | Range | Description |
|---|---|---:|---:|---|
| `angle` | Angle | `45` | `0` – `180` | Primary screen angle (degrees) / 基本の線角度（度） |
| `pitch` | Pitch | `8` | `2` – `40` | Line spacing (px) / 線の間隔（px） |
| `cross` | Cross | `1` | `0` – `1` | `>= 0.5` enables shadow cross-hatching / 0.5以上でクロス線を有効化 |
| `contrast` | Contrast | `1.0` | `0.2` – `3` | Luminance contrast remap / 輝度コントラスト |
| `invert` | Invert | `0` | `0` – `1` | `>= 0.5` swaps ink and paper / 0.5以上で白黒反転 |

---

### 5. Light Leak (`shirase.lightleak`)
Three large, domain-warped warm light blobs anchored outside frame edges/corners drift deterministically on a 12-second loop (at `speed = 1`) and screen-blend over the image.  
フレーム外周に配置した3つの暖色光がゆっくりと漂い、スクリーン合成でフィルムの光漏れを再現します。

> **Tip / 調整ヒント:** Because it uses screen blend, bright white backgrounds remain mostly unaffected while darker regions pick up the warm glow. On bright illustrations, try lowering `intensity` to `0.4–0.5` or pairing with a darker scene.  
> スクリーン合成のため白背景には乗りにくく、暗い部分（衣装や暗背景）に強く出ます。明るいイラストでは `intensity` を `0.4〜0.5` 程度に下げると馴染みやすくなります。

<p align="center">
  <img src="assets/lightleak.png" alt="Light Leak sample" width="320">
</p>

| Param ID | Name | Default | Range | Description |
|---|---|---:|---:|---|
| `intensity` | Intensity | `0.8` | `0` – `2` | Screen-blend leak strength / 光漏れの強さ |
| `size` | Size | `1.0` | `0.3` – `2.5` | Blob radius scale / 光の大きさ |
| `speed` | Speed | `0.5` | `0` – `3` | Drift speed multiplier (12 s loop at `1.0`) / 移動速度倍率 |
| `warmth` | Warmth | `0.5` | `0` – `1` | `0`: deep red-orange / 赤橙, `1`: golden yellow / 黄金色 |
| `seed` | Seed | `1` | `0` – `100` | Layout & phase seed / 配置シード値 |

---

### 6. Grunge (`shirase.grunge`)
Single-pass seeded photographic film damage: 24 fps animated fine grain, subtle brightness flicker, static vertical emulsion scratches with gate weave, static print dust specks, and vignette.  
シード固定のフィルムダメージ表現です。粒子とフリッカーのみ時間変化（24fps刻み）し、傷や埃はプリント上に固定されるため、ビデオ系グリッチとは異なる写真フィルム的な質感になります。

*(Left: Original / Center: Default / Right: Heavy — `amount 1.6, scratches 1, dust 1, vignette 0.8`)*

<p align="center">
  <img src="assets/grunge.png" alt="Grunge comparison sample" width="760">
</p>

| Param ID | Name | Default | Range | Description |
|---|---|---:|---:|---|
| `amount` | Amount | `1.0` | `0` – `2` | Master strength multiplier / 全体の強さ倍率 |
| `grain` | Grain | `0.5` | `0` – `1` | Animated fine grain / フィルム粒子 |
| `scratches` | Scratches | `0.6` | `0` – `1` | Vertical emulsion scratches (up to 14) / 縦傷の密度 |
| `dust` | Dust | `0.5` | `0` – `1` | Print dust specks (up to 240) / 埃・ゴミの量 |
| `vignette` | Vignette | `0.4` | `0` – `1` | Edge darkening / 周辺減光 |
| `seed` | Seed | `7` | `0` – `100` | Deterministic damage seed / ダメージ配置シード |

---

### 7. Deep Glow (`shirase.deepglow`)
Thresholded multi-radius bloom built with a 3-level blur pyramid and decaying weights, producing a long, smooth light skirt while leaving darks untouched.  
指定閾値以上のハイライトだけを抽出し、3段階ピラミッドぼかしと減衰ウェイトで合成するディープグローです。暗部を持ち上げず、光源の芯を保ったまま長く滑らかに滲みます。

> **Tip / 調整ヒント:** Defaults (`threshold 0.6`) are tuned for dark scenes, neon, and particle footage. For bright white-background illustrations, raise `threshold` to `0.90–0.97` so only highlights bloom.  
> デフォルト（`threshold 0.6`）は暗背景・発光素材向けです。白背景イラストに使う場合は `threshold` を `0.90〜0.97` まで上げるとハイライトだけを綺麗に光らせられます。

<p align="center">
  <img src="assets/deepglow.png" alt="Deep Glow comparison sample" width="640">
</p>

| Param ID | Name | Default | Range | Description |
|---|---|---:|---:|---|
| `threshold` | Threshold | `0.6` | `0` – `1` | Highlight extraction threshold / 発光させる輝度閾値 |
| `intensity` | Intensity | `1.0` | `0` – `3` | Added bloom strength / グローの強さ |
| `radius` | Radius | `1.0` | `0.25` – `3` | Scales all 3 pyramid blur radii / ぼかし半径の倍率 |
| `falloff` | Falloff | `0.5` | `0` – `1` | Weight decay across radii (skirt length) / 減衰のなだらかさ（裾の長さ） |
| `tint` | White Core | `0` | `0` – `1` | Pulls bloom colour toward white luminance / 発光色の白飛び・芯の強さ |

---

## Repository Structure / リポジトリ構成

```text
effectcraft-shirase-plugins/
├── README.md        # This file (EN/JA overview & showcase)
├── LICENSE          # MIT License
├── plugins/         # Ready-to-use .wasm binaries (7 files)
├── manifests/       # Reference JSON manifests (embedded inside each .wasm)
├── assets/          # Sample preview images
└── docs/            # Detailed algorithm, ABI, benchmark & caveat notes
```

## License

Released under the [MIT License](LICENSE). Free to use in personal and commercial video projects.
