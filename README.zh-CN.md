# LUT → NP3

[English](README.md) · **简体中文** · [在线使用 ↗](https://ycx81.github.io/lut-to-np3/)

---

将 `.cube` LUT 转换为尼康云创 / Flexible Color（`.NP3` `0310`）优化校准文件的单文件离线工具。无需安装任何环境：可直接点击 **[在线打开（GitHub Pages）↗](https://ycx81.github.io/lut-to-np3/)** 使用，也可下载 [`LUT-to-NP3.html`](./LUT-to-NP3.html) 本地离线打开（所有照片与 LUT 均在浏览器本地处理，不上传服务器；自动适配系统语言，并可在右上角切换 8 种语言：**English / 简体中文 / 繁體中文 / 日本語 / 한국어 / Deutsch / Français / Español**）。

![界面预览](assets/ui.jpg)

## 使用方法

1. 在线打开或用 Chrome / Edge / Safari 打开 **`LUT-to-NP3.html`**。
2. 拖入任意自定义 **`.cube` LUT** 或尼康云创 **Flexible Color（`0310`）`.NP3`** 文件，或在下拉菜单直接选用内置的 **39 款 MIT 开源胶片预设**（含新增 5 款油润浓郁精选）。
3. 可拖入或粘贴自己的照片预览效果（支持 `JPG`、`PNG`、`WebP`、`AVIF`、`TIFF` 以及 `.NEF` / `.RAF` / `.ARW` / `.CR3` / `.DNG` 等主流相机 RAW）：
   - **尼康底图基准自动还原（防滤镜二次叠加）**：上传尼康 `.NEF` / 原片 `.JPG` 时自动解析机内优化校准（含云创配方 `XMP-crd` 与 257 点曲线表），支持在 Web Worker 后台通过 `17³` 逆向 LUT 自动剥离机内彩色云创／Flexible Color 滤镜（**兼容 `HE / HE★` TicoRAW 压缩**）并补偿 `Standard / Auto` 基线，还原至 `ZeroFC` 零基准预览。
   - **纯 JS 原始 RAW（Bayer）解码**：支持离线直接解码尼康 12/14-bit 无损／未压缩 `.NEF` 及 Adobe `.DNG`（无损 JPEG SOF3 / 未压缩），内置 Z 系列机身矩阵与标定 `ZeroFC` 曲线；可在顶部状态栏随时一键切换「自动还原 ZeroFC / 纯原始 RAW (Bayer) / 保留原图内嵌预览」。
4. 按需开启可选功能：
   - **相机调色基准**：默认**标准基准（Nikon Standard）**，同步补偿 ZeroFC 的亮度曲线与 BT.601 色度（`1 / 0.799 ≈ 1.252×`），使实机反差与饱和度准确匹配常规 sRGB 预览；可选 **0 基准（ZeroFC）**用于 Log 还原或柔和反差流程（微调中的「暗部黑位 / 褪色感」设为负值可进一步下压 `0–30/255` 深暗部黑位）。
   - **叠加副 LUT / NP3（2 层双向混调，默认折叠）**：在步骤 02 展开后可选内置胶片或加载本地 **`.cube` / `.NP3`** 作为副风格，支持 **`.cube + .NP3`**、**`.NP3 + .cube`**、**`.NP3 + .NP3`** 与 **`.cube + .cube`** 全组合混调；提供**平行混调（默认推荐，原图分别走主/副风格后按比例融合，不叠双倍反差）**与**前后串联（主风格 → 副风格）**两种模式，副风格默认占比 `35%`，并支持一键**导出等效 / 融合 `33³ .cube`**（纯 sRGB→sRGB，可直接导入 Lightroom / DaVinci Resolve，单 `.NP3` 导入亦可直接转出 `.cube`）。
   - **按当前预览照片色彩优化**：遇到超出尼康参数全局表达能力的强风格 LUT 时，优先贴合当前画面中的色彩分布。
   - **机内质感与微调**（默认折叠）：按需展开，支持微调**曝光补偿**、对比度、暗部黑位／褪色感、**白平衡（色温冷暖／色调绿品）**、**色相偏移**、饱和度偏移，以及写入机内 `.NP3` 的清晰度与锐化（含标准／胶片柔化／街拍硬朗快捷预设）。
5. 点击 **下载 NP3**（默认沿用英文/ASCII LUT 名称保存，例如 `Portra 400.NP3`，可直接复制到存储卡根目录或 `NIKON/CUSTOMPC/` 目录通过相机菜单「管理优化校准 → 载入/保存 → 复制到照相机」导入，每目录最多 30 个；批量超 30 个或兼容旧机型可切换为 **`PICCON01–99`**，最多 99 个；若导入含中文的文件名，界面会强制提示输入英文/数字名称以确保相机读卡可识别；支持 Z8 C 3.00+、Z6 III、Zf v2.0+、Z50 II、Z5 II 等支持 Flexible Color 的尼康机身）。

## 转换对比（原图 / 目标 LUT / 导出 NP3）

以下对比均由 Nikon Z8 `.NEF` 原片经本工具拟合并导出 `.NP3` 后，通过尼康工坊（NX Studio）渲染引擎直接输出对比（包含用户自备厂商 LUT 及内置开源 LUT 的实测效果）：

### Fujifilm PROVIA
![Fujifilm PROVIA](assets/compare-01.jpg)

### Ricoh GR Positive Film
![Ricoh GR Positive Film](assets/compare-02.jpg)

### Fujifilm Velvia
![Fujifilm Velvia](assets/compare-03.jpg)

### CineStill 800T (5219)
![CineStill 800T](assets/compare-04.jpg)

### Fujifilm Classic Chrome
![Fujifilm Classic Chrome](assets/compare-05.jpg)

### Kodak Portra 400
![Kodak Portra 400](assets/compare-06.jpg)

### Fujifilm ACROS+Ye
![Fujifilm ACROS+Ye](assets/compare-07.jpg)

### Kodak Vision3 250D / 2383
![Kodak Vision3 250D / 2383](assets/compare-08.jpg)

## 内置开源预设（39 款 · 全部 MIT 许可）

| 分类 | 预设列表 |
| :--- | :--- |
| **Fujifilm 开源模拟（4）** | PRO Neg. Hi、ACROS+R、ACROS+Ye、ACROS+G |
| **电影胶片与印片（5）** | Kodak Vision3 50D / 2383、Vision3 250D / 2383、Vision3 500T / 2383、CineStill 800T (5219)、Fuji Eterna Vivid / 3513 |
| **GRKit 同源配方（6）** | Kodak Aerocolor IV、Fuji Eterna 500T / 3523XD、Kodak Tri-X 400、Tri-X 红滤镜、Eastman Double-X 5222、Ilford HP5 Plus 400 |
| **经典胶卷精选（19）** | Portra 160、Portra 400、Portra 800、Gold 200、Ektar 100、Ektachrome E100D、Kodachrome 64、Fuji Pro 160C、Pro 400H、Fuji Pro 800Z、Provia 400X、Astia 100F、Velvia 50、Acros 100、Agfa Vista 200、Agfa Precisa 100、Kodak T-Max 400、Ilford Delta 100、Ilford XP2 |
| **油润浓郁精选（5）** | Kodak 2393 院线印片、Fuji Fortia SP 50、Kodak Portra 400 VC、Agfa Ultra 100、Superia X-TRA 400 |

### 更多厂商官方 LUT（需自行下载后拖入）

出于厂商授权条款限制，本公开版未直接内置富士官方与理光官方色彩文件；你可前往以下官方页面获取 `.cube` LUT 或参考资料，下载后直接拖入本工具转换（已内置 `F-Log` / `F-Log2` / `F-Log2 C` 与 `sRGB` 输入空间支持）：

- **Fujifilm 官方 LUT 下载页**：https://www.fujifilm-x.com/global/support/download/lut/
- **Ricoh GR 图像控制官方说明**：https://www.ricoh-imaging.co.jp/english/products/gr-3/feature/03/

## 说明与开源致谢

- `.NP3`（Flexible Color `0310`）并非任意 3D LUT 容器，而是由 17 点三次样条亮度曲线、全局饱和度、8 色混合器与三段色彩分级组成的参数配置；本工具基于尼康工坊渲染引擎逐项实测标定的物理模型与双专家残差网络进行感知拟合。
- 支持 `sRGB`、`Rec.709`、`Nikon N-Log`、`Fujifilm F-Log / F-Log2 / F-Log2 C` 及自定义前置 Log 转换表输入。
- 本项目使用并遵守以下 **MIT 许可**开源项目（完整许可文本亦保留于 `LUT-to-NP3.html` 内的 `#third-party-license` 区块）：
  - [`nikon-flexible-color-picture-control`](https://github.com/ssssota/nikon-flexible-color-picture-control) — Copyright (c) 2025 TOMIKAWA Sotaro (**MIT**)，用于 `.NP3` 二进制序列化与校验。
  - [`spectral_film_lut`](https://github.com/JanLohse/spectral_film_lut) — Copyright (c) Jan Lohse (**MIT**)，电影胶片与印片光谱模型预设来源。
  - [`GRKit`](https://github.com/ahonn/GRKit) — Copyright (c) ahonn (**MIT**)，GRKit 同源胶片配方来源。
  - [`t3mujinpack`](https://github.com/t3mujinpack/t3mujinpack) — Copyright (c) João Almeida (**MIT**)，经典胶卷 HaldCLUT 来源。
  - [`Film-Luts`](https://github.com/YahiaAngelo/Film-Luts) — Copyright (c) Yahia Angelo (**MIT**)，开源胶片、印片与 X-Trans III 模拟 LUT 来源。
  - [`derby-film`](https://github.com/joinfiber/derby-film) — Copyright (c) 2026 Derby contributors (**MIT**)，光谱建模 Superia X-TRA 400 LUT 来源。

## 开源协议

本项目整体采用 **GNU Affero 通用公共许可证 v3.0（`AGPL-3.0-only`）**，详见 [LICENSE](LICENSE) 与 [NOTICE.md](NOTICE.md)。

- 任何基于本项目的二次分发、衍生版本或修改后的在线部署（含网页服务、小程序等网络交互形式），必须保留指向 **`YCX81/lut-to-np3`** 的原始署名，并以 `AGPL-3.0-only` 公开全部对应源代码。
- 你使用本工具导出的 `.NP3` / `.cube` 文件本身**不受** AGPL-3.0 传染限制。

