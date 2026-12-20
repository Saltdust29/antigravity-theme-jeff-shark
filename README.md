<p align="center">
  <img src="assets/logo.png" width="140" alt="Jeff the Land Shark pixel logo" />
</p>

<h1 align="center">Jeff the Land Shark — Antigravity UI Theme</h1>

<p align="center">
  Cozy <strong>16-bit pixel art</strong> UI theme plugin (Dark &amp; Light) for Antigravity with eye-friendly <strong>Morandi color palettes</strong>, matching Prism syntax highlighting, and a tiny <strong>8-frame animated Jeff</strong> patrolling along the top edge of your chat box — dressed differently in each mode!<br/>
  一套采用 <strong>16-bit 像素风</strong>与低饱和护眼<strong>莫兰迪配色</strong>的 Antigravity 双模式主题插件，深色与浅色各自拥有专属服装、首页壁纸与性格截然不同的 <strong>8 帧逐帧动画迷你杰夫</strong>。
</p>

---

## Preview / 预览

| Dark Mode · 咩咩睡鲨 (Shark in Sheep's Clothing) | Light Mode · 小小观光客 (Sunshine Land Shark) |
| :---: | :---: |
| ![Dark Home Wallpaper — Sheep-Pajama Jeff](assets/home-dark.jpg) | ![Light Home Wallpaper — Summer Tourist Jeff](assets/home-light.jpg) |

## Features / 特性

- **Dual Outfits / 双模式专属皮肤**
  - **Light Mode — 小小观光客 (*Sunshine Land Shark*):** sunglasses, pastel floral lei, mint-teal tropical beach shirt, sunlit coastal pixel waves (`#EEF2F1` soft linen base).
  - **Dark Mode — 咩咩睡鲨 (*Shark in Sheep's Clothing*):** fluffy wool onesie with eye-covering shaggy bangs, starry blue nightcap with pom-pom, periwinkle ribbon bow & shiny gold bell, charcoal paws, slate shark tail, moonlit cloud & floating sheep (`#1B222C` dusty slate base).
- **Distinct 8-Frame Pet Choreographies / 两种性格的 8 帧逐帧小剧场**
  - Both modes feature a tiny crisp pixel Jeff patrolling right along the top edge of the chat input box (4-frame alternating-leg walk cycle + sit + jump + belly sploot + curled nap, zero JS, `prefers-reduced-motion` friendly).
  - **Light (42s energetic sightseeing loop):** brisk stride (`0.52s`), double hops, sunbathing sploots, pixel sun ☀ / bubble / note ♪ / sparkle ✦ / coral heart ♥ emotes.
  - **Dark (56s sleepy bedtime loop):** slow drowsy waddle (`0.82s`), long curled naps, sleepy startle twitch, pixel crescent moon ☾ / drifting `z Z` / stars ✦ / dusky-rose heart ♥ emotes.
- **Eye-Friendly Morandi Palettes / 莫兰迪护眼配色**：low-saturation UI & 18-token Prism syntax colors tuned to WCAG AA contrast in both modes, with `"rendering": "pixelated"` enabled across all wallpaper layers.

## Installation / 安装方法

### Option 1: Git Clone（推荐）

**macOS / Linux:**

```bash
git clone https://github.com/Saltdust29/antigravity-theme-jeff-shark.git \
  ~/.gemini/config/plugins/jeff-the-land-shark
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/Saltdust29/antigravity-theme-jeff-shark.git `
  "$env:USERPROFILE\.gemini\config\plugins\jeff-the-land-shark"
```

### Option 2: Download ZIP

1. Download and extract this repository.
2. Place the extracted folder at:
   - **macOS / Linux:** `~/.gemini/config/plugins/jeff-the-land-shark/`
   - **Windows:** `%USERPROFILE%\.gemini\config\plugins\jeff-the-land-shark\`
3. Ensure `plugin.json` is directly inside the `jeff-the-land-shark/` directory.

### Apply the Theme / 启用主题

1. Open **Settings > Appearance > Preset** (or open the plugin card in **Customizations / Plugins**).
2. Select **Jeff the Land Shark** and switch between **Light** and **Dark** modes.
3. Open **New chat** / Home or any conversation to preview the wallpapers and animated pixel Jeff.

## Structure / 目录结构

```text
jeff-the-land-shark/
├── plugin.json
├── themes/
│   ├── jeff-dark.json
│   └── jeff-light.json
└── assets/
    ├── logo.png
    ├── home-dark.jpg
    ├── home-light.jpg
    ├── chat-dark.svg
    ├── chat-light.svg
    ├── chat-column-dark.svg
    └── chat-column-light.svg
```

## License / 许可证

This project is licensed under the [MIT License](LICENSE).

本项目采用 [MIT 许可证](LICENSE) 开源。
