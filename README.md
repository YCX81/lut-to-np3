# LUT → NP3

**English** · [简体中文](README.zh-CN.md) · [Live Demo ↗](https://ycx81.github.io/lut-to-np3/)

---

A single-file, 100% client-side converter that fits `.cube` LUTs into **Nikon Imaging Cloud / Flexible Color (`.NP3` `0310`)** Picture Control files. Launch directly via **[GitHub Pages (Live Web App) ↗](https://ycx81.github.io/lut-to-np3/)**, or download [`LUT-to-NP3.html`](./LUT-to-NP3.html) to run completely offline in your browser (all photos and LUTs stay on your device; auto-detects system language and supports 8 languages — **English / 简体中文 / 繁體中文 / 日本語 / 한국어 / Deutsch / Français / Español** — via the top-right language menu).

![UI Overview](assets/ui-en.jpg)

## How to Use

1. Open the live page or launch **`LUT-to-NP3.html`** in Chrome, Edge, or Safari.
2. Drop any custom **`.cube` LUT** or Nikon Imaging Cloud **Flexible Color (`0310`) `.NP3`** file, or choose one of the **39 built-in MIT-licensed film presets** (including 5 new Rich & Glossy film looks) from the dropdown.
3. Drop or paste your own photo to preview the look (supports `JPG`, `PNG`, `WebP`, `AVIF`, `TIFF`, and `.NEF` / `.RAF` / `.ARW` / `.CR3` / `.DNG` camera RAW files):
   - **Automatic Nikon ZeroFC Baseline Recovery (No Double-Stacking)**: Automatically reads Nikon `.NEF` / camera `.JPG` Picture Control metadata (`XMP-crd` + 257-entry tone curve LUT) and strips baked-in color Imaging Cloud / Flexible Color looks via a `17³` inverse 3D LUT in a background Web Worker (**works even on proprietary Nikon `HE / HE★` TicoRAW NEFs**), plus `Standard / Auto` inverse baseline compensation.
   - **Pure-JS Raw Bayer Decoding**: Decodes 12/14-bit Nikon Lossless/Uncompressed `.NEF` and Adobe `.DNG` (Uncompressed & Lossless JPEG SOF3) directly in the browser with Z-series camera matrices and a calibrated `ZeroFC` shoulder curve; toggle anytime between *Auto ZeroFC*, *Raw Bayer*, and *Embedded Preview*.
4. Optional controls:
   - **Camera Grading Baseline**: Defaults to **Standard Baseline (Nikon Standard)**, compensating both Nikon ZeroFC tone curve and BT.601 chroma (`1 / 0.799 ≈ 1.252×`) for accurate in-camera contrast and saturation on sRGB LUTs, with a **Zero Baseline (ZeroFC)** option for Log-to-Rec.709 or direct ZeroFC workflows (negative **Black Point / Matte (Black Fade)** values also crush deep `0–30/255` shadows cleanly).
   - **Overlay LUT / NP3 (Bidirectional 2-Layer Blending, collapsed by default)**: Expand inside Step 02 to layer any built-in preset or local **`.cube` / `.NP3`** file on top of your primary look — supports **`.cube + .NP3`**, **`.NP3 + .cube`**, **`.NP3 + .NP3`**, and **`.cube + .cube`** mixing. Includes **Parallel Blend (default — applies both looks independently and mixes without doubling contrast)** and **Serial Chain (`Primary → Secondary`)**, defaults to `35%` weight, and supports one-click **Export `33³ .cube`** (pure sRGB→sRGB for Lightroom / DaVinci Resolve — also converts a single `.NP3` directly to `.cube`).
   - **Optimize for Current Photo**: Prioritizes colors present in your current preview image when fitting strong stylistic LUTs that exceed global parameter limits.
   - **In-Camera Texture & Fine-Tune** *(collapsed by default)*: Expand to adjust **Exposure Offset**, Contrast, Black Point / Matte, **White Balance (Temp & Tint)**, **Hue Shift**, and Saturation, or configure in-camera Clarity and Sharpening written directly into the `.NP3` file (`Standard` / `Soft Film` / `Crisp Street` quick presets included).
5. Click **Download NP3 ↓** (defaults to keeping your English/ASCII LUT name as the `.NP3` filename, e.g. `Portra 400.NP3`, ready to copy directly to your memory card root or `NIKON/CUSTOMPC/` for in-camera import via **Manage Picture Control → Load/Save → Copy to camera** on Z8 FW 3.00+, Z6 III, Zf FW 2.0+, Z50 II, Z5 II, etc. — up to 30 files per folder; switch **Export Filename** to **`PICCON01–99`** for up to 99 files or older bodies. Non-ASCII filenames trigger an English-name prompt because Nikon cameras skip non-ASCII `.NP3` filenames on card import).

## Sample Comparisons (Original / Target LUT / Exported NP3)

All 8 triptychs below are rendered directly from Nikon Z8 `.NEF` RAW files through Nikon NX Studio's engine after fitting and exporting `.NP3` files with this tool (covering both user-supplied vendor LUTs and built-in open-source LUTs):

### Fujifilm PROVIA
![Fujifilm PROVIA](assets/compare-01-en.jpg)

### Ricoh GR Positive Film
![Ricoh GR Positive Film](assets/compare-02-en.jpg)

### Fujifilm Velvia
![Fujifilm Velvia](assets/compare-03-en.jpg)

### CineStill 800T (5219)
![CineStill 800T](assets/compare-04-en.jpg)

### Fujifilm Classic Chrome
![Fujifilm Classic Chrome](assets/compare-05-en.jpg)

### Kodak Portra 400
![Kodak Portra 400](assets/compare-06-en.jpg)

### Fujifilm ACROS+Ye
![Fujifilm ACROS+Ye](assets/compare-07-en.jpg)

### Kodak Vision3 250D / 2383
![Kodak Vision3 250D / 2383](assets/compare-08-en.jpg)

## Built-in Presets (39 · All MIT-Licensed)

| Category | Presets |
| :--- | :--- |
| **Fujifilm Open-Source Looks (4)** | PRO Neg. Hi, ACROS+R, ACROS+Ye, ACROS+G |
| **Cinema & Print Film (5)** | Kodak Vision3 50D / 2383, Vision3 250D / 2383, Vision3 500T / 2383, CineStill 800T (5219), Fuji Eterna Vivid / 3513 |
| **GRKit Film Recipes (6)** | Kodak Aerocolor IV, Fuji Eterna 500T / 3523XD, Kodak Tri-X 400, Tri-X / Red Filter, Eastman Double-X 5222, Ilford HP5 Plus 400 |
| **Classic Film Stocks (19)** | Portra 160, Portra 400, Portra 800, Gold 200, Ektar 100, Ektachrome E100D, Kodachrome 64, Fuji Pro 160C, Pro 400H, Fuji Pro 800Z, Provia 400X, Astia 100F, Velvia 50, Acros 100, Agfa Vista 200, Agfa Precisa 100, Kodak T-Max 400, Ilford Delta 100, Ilford XP2 |
| **Rich & Glossy Film (5)** | Kodak 2393 Print, Fuji Fortia SP 50, Kodak Portra 400 VC, Agfa Ultra 100, Superia X-TRA 400 |

### Official Vendor LUTs (Download Separately)

To respect vendor licensing terms, proprietary Fujifilm and Ricoh LUT files are not bundled in this public distribution. You can download official `.cube` LUTs directly from the vendors and drop them into the app (`F-Log` / `F-Log2` / `F-Log2 C` and `sRGB` input spaces are built in):

- **Fujifilm Official LUT Downloads**: https://www.fujifilm-x.com/global/support/download/lut/
- **Ricoh GR Image Control Reference**: https://www.ricoh-imaging.co.jp/english/products/gr-3/feature/03/

## Technical Notes & Third-Party Licenses

- `.NP3` (Flexible Color `0310`) is a parametric Picture Control consisting of a 17-point natural cubic spline tone curve, global saturation, an 8-hue Color Blender, and 3-zone Color Grading. This tool fits looks perceptually using a physics-based forward model and a dual-expert residual MLP calibrated directly against Nikon NX Studio's rendering engine.
- Supports `sRGB`, `Rec.709`, `Nikon N-Log`, `Fujifilm F-Log / F-Log2 / F-Log2 C`, and custom Pre-LUT Log transforms.
- **Open-Source Attributions (MIT License)** — full license texts are also embedded inside `LUT-to-NP3.html` (`#third-party-license`):
  - [`nikon-flexible-color-picture-control`](https://github.com/ssssota/nikon-flexible-color-picture-control) — Copyright (c) 2025 TOMIKAWA Sotaro (**MIT**) — `.NP3` binary serialization.
  - [`spectral_film_lut`](https://github.com/JanLohse/spectral_film_lut) — Copyright (c) Jan Lohse (**MIT**) — Cinema & print film LUTs.
  - [`GRKit`](https://github.com/ahonn/GRKit) — Copyright (c) ahonn (**MIT**) — GRKit film recipes.
  - [`t3mujinpack`](https://github.com/t3mujinpack/t3mujinpack) — Copyright (c) João Almeida (**MIT**) — Classic film stock HaldCLUTs.
  - [`Film-Luts`](https://github.com/YahiaAngelo/Film-Luts) — Copyright (c) Yahia Angelo (**MIT**) — Open-source film, print & X-Trans III LUTs.
  - [`derby-film`](https://github.com/joinfiber/derby-film) — Copyright (c) 2026 Derby contributors (**MIT**) — Spectral Superia X-TRA 400 LUT.

## License

This project is licensed under the **GNU Affero General Public License v3.0 only (`AGPL-3.0-only`)** — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).

- Any redistribution, fork, or modified hosted deployment (including web apps and mini-programs) must preserve attribution to **`YCX81/lut-to-np3`** and release the full corresponding source code under `AGPL-3.0-only`.
- `.NP3` and `.cube` files you export with this tool are **not** covered by AGPL-3.0.

