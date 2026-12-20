<p align="center">
  <img src="assets/logo.png" width="140" alt="Jeff the Land Shark logo" />
</p>

<h1 align="center">Jeff the Land Shark — Antigravity UI Theme</h1>

<p align="center">
  Playful <strong>Dark &amp; Light</strong> UI theme plugin for Antigravity featuring a sumi-e ink and Japanese watercolor aesthetic, matching Prism syntax highlighting, and an animated surfing Jeff right above your chat box.<br/>
  一套包含深色 / 浅色双模式的 Antigravity 自定义主题插件，采用水墨与日式水彩风格，自带配套代码高亮与聊天气泡上方的动态冲浪杰夫挂件。
</p>

---

## Preview / 预览

| Dark Mode / 深色模式 | Light Mode / 浅色模式 |
| :---: | :---: |
| ![Dark Home Wallpaper](assets/home-dark.jpg) | ![Light Home Wallpaper](assets/home-light.jpg) |

## Features / 特性

- **Paired Dark & Light themes** (`jeff-dark.json` & `jeff-light.json`) under the same preset label `Jeff the Land Shark`.
- **Custom Home wallpapers** with soft fade masks into the UI background.
- **Subtle Chat background SVGs** and **animated Chat Column SVG** (`prefers-reduced-motion` friendly).
- **Ocean-inspired syntax highlighting** tuned for readability in both modes.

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
2. Select **Jeff the Land Shark** (Light or Dark mode).
3. Open a new chat / Home screen to preview the wallpapers and animation.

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

## License & Fan Art Disclaimer / 许可与版权声明

- **Theme configuration & non-character SVGs** (`plugin.json`, `themes/*.json`, `assets/chat-dark.svg`, `assets/chat-light.svg`, `README.md`) are licensed under the **MIT License** (see [LICENSE](LICENSE)).
- **Character artwork excluded:** `assets/home-dark.jpg`, `assets/home-light.jpg`, `assets/logo.png`, and the embedded raster sprite inside `assets/chat-column-dark.svg` / `assets/chat-column-light.svg` are **NOT** covered by the MIT License.
- **Unofficial fan project:** *Jeff the Land Shark* is the trademark and copyrighted character of **Marvel Characters, Inc. / The Walt Disney Company**. This repository is an unofficial, non-commercial fan theme and is not affiliated with or endorsed by Marvel, Disney, or Google. If you are a rights holder and want any asset removed, please open an issue.

---

- **主题配置与非角色装饰 SVG** 按 MIT 协议开源（见 [LICENSE](LICENSE)）。
- **角色插画排除在 MIT 协议之外**：上述包含 Jeff 形象的图片及内嵌位图不属于 MIT 授权范围。
- **非官方同人声明**：*Jeff the Land Shark* 角色版权及商标归漫威（Marvel / Disney）所有。本项目仅为非商用个人兴趣与同人分享，与 Marvel、Disney 或 Google 无关；如涉及权利争议请通过 Issue 联系移除。
