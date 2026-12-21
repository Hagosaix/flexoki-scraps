# Flexoki Themes for Google Antigravity App (`v2.42+`)

**[简体中文](#简体中文) | [English](#english)**

---

<a id="简体中文"></a>

适用于 **Google Antigravity App（`v2.42.0+` 适配）** 的 Flexoki 纸墨护眼主题插件包（`v1.0.0`）。全套包含 3 组风格变种，每组均配齐浅色（Light）与深色（Dark）成对配置，共 6 套主题，跟随客户端外观模式自动切换。

*(关于 Flexoki 设计背景与屏幕视觉疲劳原理，详见仓库根目录 [总 README](../README.md)。)*

## 内置变种说明（客观特性）

| 预设名称 | 对应主题文件 | 色彩与对比度特性 |
| :--- | :--- | :--- |
| **`Flexoki`**（官方正统版） | `05-flexoki-classic-dark.json`<br>`06-flexoki-classic-light.json` | 100% 忠实还原 Steph Ango 官方标准 `Paper (#FFFCF0)` 与 `Black (#100F0F)` 规范，搭配经典钢笔蓝墨（`#205EA6` / `#4385BE`）交互点缀，保留清脆利落的纸质印刷反差。 |
| **`Flexoki Soft`**（低反差柔和版） | `01-flexoki-soft-dark.json`<br>`02-flexoki-soft-light.json` | 收敛明暗两端的峰值反差：亮色主背景降半阶至旧书羊皮暖纸（`#F2F0E5`）配暖浓墨正文（`#282726`）；暗色主阅读区微提亮至暖炭砚色（`#1C1B1A`）并将侧边栏压暗至 `#100F0F`，搭配松石青墨（`#1C6C66` / `#3AA99F`）点缀。 |
| **`Flexoki Amber`**（低蓝光暖烛版） | `03-flexoki-amber-dark.json`<br>`04-flexoki-amber-light.json` | 沿用 `Flexoki Soft` 的低反差底色，同时将界面交互色与高频代码高亮中的冷蓝、冷青色全面替换为赤陶橙（`#9D4310` / `#DA702C`）、琥珀金与草木橄榄绿，大幅降低短波蓝光占比。 |

## 选型建议（个人主观推荐）

- **日常主力推荐（明亮室内 + 官方正统 `Flexoki` 浅色）**：就个人长期在 Antigravity 中进行 AI 协同开发与阅读大段 Markdown 响应的体验而言，最推荐在**环境光线充足的室内**使用官方正统 **`Flexoki`（Light）**，能够在文字清晰度、纸墨温润感与长时间专注耐受度之间取得最佳平衡。
- **何时切换 `Soft` 或 `Amber`**：若室内环境光线偏暗，或你的显示器亮度较高、对正统 `#FFFCF0` 仍感到轻微刺眼，可尝试 **`Flexoki Soft`**；若在深夜加班或需要进一步减少屏幕蓝光刺激，可切换至 **`Flexoki Amber`**。
- **关于深色模式（Dark）**：个人体验上，深色背景对于长时间高密度文本阅读的抗疲劳效果不如浅色系，建议仅在 **OLED 显示设备**（省电及延长面板寿命）或**环境照度严重不足**时使用（条件允许时仍建议保持室内照明充足）。

## 安装与启用

1. 将本目录复制（或软链接）到 Antigravity 全局插件目录下，并将文件夹命名为 `flexoki`：
   - **Windows**: `%USERPROFILE%\.gemini\config\plugins\flexoki`
   - **macOS / Linux**: `~/.gemini/config/plugins/flexoki`
2. 打开 Google Antigravity App（`v2.42.0+`），进入左侧 **Plugins > Installed**，在 **Flexoki Eye-Care Themes** 卡片上点击 **Apply**；后续可随时在 **Settings > Appearance > Preset** 中切换 `Flexoki`、`Flexoki Soft` 或 `Flexoki Amber`。

---

<a id="english"></a>

## English

Unofficial [Flexoki](https://stephango.com/flexoki) theme plugin bundle (`v1.0.0`) tailored for **Google Antigravity App (`v2.42.0+`)**. Includes 3 preset variants, each shipping as an automatic **Light & Dark pair** (6 themes total).

*(For general background on Flexoki and visual fatigue ergonomics, see the [root README](../README.md).)*

### Included Variants (Objective Specs)

| Preset Name | Theme Files | Visual Characteristics |
| :--- | :--- | :--- |
| **`Flexoki`** (Official Classic) | `05-flexoki-classic-dark.json`<br>`06-flexoki-classic-light.json` | Faithful 1:1 implementation of Steph Ango's upstream `Paper (#FFFCF0)` and `Black (#100F0F)` specification with classic fountain-pen blue (`#205EA6` / `#4385BE`) accents for crisp print-like contrast. |
| **`Flexoki Soft`** (Reduced Contrast) | `01-flexoki-soft-dark.json`<br>`02-flexoki-soft-light.json` | Softens extreme luminance peaks: steps Light background down to aged parchment (`#F2F0E5`) with charcoal ink (`#282726`), and lifts Dark reading canvas to warm slate (`#1C1B1A`) with recessed `#100F0F` sidebars and cyan-jade (`#1C6C66` / `#3AA99F`) accents. |
| **`Flexoki Amber`** (Low-Blue-Light) | `03-flexoki-amber-dark.json`<br>`04-flexoki-amber-light.json` | Built on the softened surfaces of `Flexoki Soft`, replacing cool blue/cyan UI accents and high-frequency syntax tokens with warm terracotta (`#9D4310` / `#DA702C`), amber gold, and olive green to minimize blue wavelengths. |

### Selection Guide (Personal Recommendation)

- **Recommended Daily Driver — Well-Lit Room + Classic `Flexoki` (Light)**: Based on personal daily usage—especially reading long, Markdown-heavy AI responses and code diffs—**official Classic `Flexoki` in Light mode** within a well-lit room offers the best balance of text sharpness, visual comfort, and all-day stamina.
- **When to Use `Soft` or `Amber`**: If your ambient room lighting is dimmer or `#FFFCF0` still feels slightly bright on your monitor, switch to **`Flexoki Soft`**. For late-night sessions where cool light feels overstimulating, use **`Flexoki Amber`**.
- **On Dark Mode**: Subjectively, dark backgrounds are less effective than warm light themes at preventing fatigue during heavy reading; I mainly recommend Dark mode for **OLED displays** (power saving and panel longevity) or **unavoidably dim environments** (though keeping your workspace well-lit is healthier for your eyes).

### Installation

1. Copy (or symlink) this directory to your global Antigravity plugins folder and name it `flexoki`:
   - **Windows**: `%USERPROFILE%\.gemini\config\plugins\flexoki`
   - **macOS / Linux**: `~/.gemini/config/plugins/flexoki`
2. In Google Antigravity App (`v2.42.0+`), navigate to **Plugins > Installed > Flexoki Eye-Care Themes** and click **Apply**, or switch presets anytime via **Settings > Appearance > Preset**.
