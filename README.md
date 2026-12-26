# Obsidian Prism for Orca

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

**13 paired app and terminal themes** for [Orca](https://orca.dev/plugins/chibarie/obsidian-prism-themes-orca). Choose a classic palette, a landscape or a silent 12-second Prism-Spectrum loop. All media ships in the plugin. No plugin code, network access or permissions.

**13 套界面主题，每套都有同名的 16 色终端配色**。保留原有 6 套经典主题，新增 6 幅风景和「棱镜流光」。所有资源均在本地，纯数据插件，不运行脚本，不申请权限。

![Obsidian Prism for Orca Cover](images/cover.png)

---

## Choose a theme / 如何使用

1. **Settings → Appearance / 设置 → 外观**：分别选择浅色和深色界面主题。选择「跟随系统」即可自动切换。Pick a light and a dark app theme; System follows your OS.
2. **Settings → Terminal / 设置 → 终端**：选择同名终端主题。界面和终端独立设置。Select the matching terminal palette separately.
3. **Background Opacity / 背景不透明度**：使用风景或流光时，将终端背景不透明度从 `1` 调到 `0.8`。壁纸透过终端和独立聊天画布显示，编辑器、侧栏和与终端同页分屏的聊天仍保持实色。Set terminal Background Opacity to `0.8` to see the wallpaper in terminals and standalone chats. Editors, sidebars and chats split beside terminals stay opaque.

### Landscapes and motion / 风景与动态主题

| Dark / 深色 | Light / 浅色 |
| :--- | :--- |
| 极光湾 · Aurora | 雾岚 · Haze |
| 晚霞 · Afterglow | 暖沙 · Dunes |
| 月海 · Moonrise | 碧湖 · Lagoon |
| 棱镜流光 · Prism-Spectrum | |

![Six landscapes with sampled color palettes](images/screenshot-scenes.png)

If the background is still opaque, check **Reduce Visual Effects** in Orca and **Transparency effects** in Windows. 如果壁纸仍不可见，请检查 Orca 的「减少视觉效果」和 Windows 的「透明效果」。

Prism-Spectrum uses a static frame when reduced motion is on or video playback is unavailable. Orca pauses the loop when the window loses focus or a dialog opens. Only this theme plays video.

仅「棱镜流光」播放视频。开启减少动态效果或无法播放时使用静态图。窗口失焦或打开对话框时暂停。风景色板在发布前从壁纸取色，无需运行时采样。

![Prism-Spectrum still and terminal colors](images/screenshot-spectrum.png)

### Classic palettes / 经典配色

The six original theme IDs are unchanged. All themes include Markdown headings and links, Git additions and deletions, and a translucent editor selection so search matches stay visible. If a saved terminal palette still has the old colors, reselect it under Terminal.

原有主题 ID 不变。全系列增加 Markdown 标题、链接和增删行着色，修正按钮文字、Git 状态与浅色终端的对比度，并采用半透明编辑器选区，避免遮住查找结果。如果终端仍使用旧色板，在「终端」设置中重新选择同名主题。

| Theme / 主题 | Base | Palette Character / 色彩风格 | Terminal |
| :--- | :---: | :--- | :---: |
| **Obsidian Prism · 深空黑曜 (Obsidian Dark)** | Dark | Deep obsidian surface with crisp cobalt-violet accents | 16-color |
| **Obsidian Prism · 钛晶深蓝 (Titanium Dark)** | Dark | Cool metallic titanium navy with high-contrast code tokens | 16-color |
| **Obsidian Prism · 暖炭玄岩 (Warm Charcoal)** | Dark | Warm charcoal surface with amber & terracotta highlights | 16-color |
| **Obsidian Prism · 白昼冷晶 (Daylight Crystal)** | Light | Crisp daylight alabaster-blue for low-fatigue daytime coding | 16-color |
| **Obsidian Prism · 暖白画册 (Warm Alabaster)** | Light | Editorial warm paper palette with gentle warm contrast | 16-color |
| **Obsidian Prism · 星云钛白 (Titanium Nebula)** | Light | Clean titanium white paired with cool nebula blue accents | 16-color |

### Dark Collection / 深色系列
![Dark Themes Preview](images/screenshot-dark-themes.png)

### Light Collection / 浅色系列
![Light Themes Preview](images/screenshot-light-themes.png)

---

## Installation / 安装方式

Requires **Orca 1.4.254+** for v2.3.0. For Orca 1.4.246–1.4.253 use [v2.2.6](https://github.com/ChibaRie/obsidian-prism-themes-orca/tree/v2.2.6). 本版最低支持 Orca 1.4.254；较早版本请保留 v2.2.6。

1. **Orca Plugin Directory / 插件市场安装**：
   Open the [plugin listing](https://orca.dev/plugins/chibarie/obsidian-prism-themes-orca), or go to **Settings → Plugins**, search for **Obsidian Prism for Orca** and choose **Install** or **Update**.
2. **Git URL**：
   In **Settings → Plugins → Add plugin → Git URL**, paste:
   ```text
   https://github.com/ChibaRie/obsidian-prism-themes-orca
   ```

---

## Credits & License / 致谢与许可

Unofficial community port. Palettes: [Tisu769871669/orca-obsidian-prism](https://github.com/Tisu769871669/orca-obsidian-prism) and [Obsidian Prism by RMvdesi](https://github.com/RMvdesi/obsidian-prism). Landscapes, color sampling and Prism-Spectrum: [XiGuaOhh/codex-prism](https://github.com/XiGuaOhh/codex-prism) via [ChibaRie/OrcaObsidianPrism](https://github.com/ChibaRie/OrcaObsidianPrism). The separate desktop suite's Dock, chat controls and background services are not part of this theme pack.

Released under **GPL-3.0-only**. See [LICENSE](LICENSE), [NOTICE](NOTICE), and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
