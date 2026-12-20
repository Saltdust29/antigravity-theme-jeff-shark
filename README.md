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

## License / 许可证

This project is licensed under the [MIT License](LICENSE).

本项目采用 [MIT 许可证](LICENSE) 开源。
