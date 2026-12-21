# Flexoki Themes for Google AI Studio

**[简体中文](#简体中文) | [English](#english)**

---

<a id="简体中文"></a>

适用于 **Google AI Studio（`aistudio.google.com`）** 的非官方 Flexoki 纸墨护眼 UserCSS 样式包（`v0.1.0`）。提供相互独立的**浅色（Light）**与**深色（Dark）**两套脚本，完整覆盖新版 v4 工作区与底部 Composer（`--v4-*`）、v3 对话气泡与编排面板（`--color-v3-*`）、GFM 五类告警块、Search Grounding 胶囊、Angular Material（M2 / M3 `--mat-*`）及 Highlight.js 代码语法高亮，色彩与代码高亮体系与本库 [Antigravity App 主题](../antigravity-app-2.42) 完全统一。

*(关于 Flexoki 设计背景与屏幕视觉疲劳原理，详见仓库根目录 [总 README](../README.md)。)*

## 文件与内置变种说明（客观特性）

本目录拆分为两个独立的 `.user.css` 文件，互不干扰（可在 Stylus 弹出菜单中随时勾选切换，注意同一时间仅启用其中一个）：

| 文件 | 默认预设（预设 A · `Classic`） | 代码内可选变种（第 3 节注释切换） |
| :--- | :--- | :--- |
| [`google-ai-studio-light.user.css`](./google-ai-studio-light.user.css) | **官方正统浅色**：`Paper (#FFFCF0)` 主画布 + `#F2F0E5` 侧栏/参数栏/代码块 + 钢笔蓝（`#205EA6`）+ AGY 原版 `600` 阶代码高亮 | **预设 B（`Flexoki Soft`）**：`#F2F0E5` 羊皮纸低反差画布 + 松石青（`#1C6C66`）<br>**预设 C（`Flexoki Amber`）**：`#F2F0E5` 羊皮纸底 + 赤陶暖橘（`#9D4310`）+ 去蓝光代码高亮 |
| [`google-ai-studio-dark.user.css`](./google-ai-studio-dark.user.css) | **官方正统深色**：`Black (#100F0F)` 纯墨画布（OLED 友好）+ `#1C1B1A` 侧栏/代码块 + 钢笔蓝（`#4385BE`）+ AGY 原版 `400` 阶代码高亮 | **预设 B（`Flexoki Soft`）**：`#1C1B1A` 暖炭抗光晕画布 + `#100F0F` 下沉侧栏 + 松石青（`#3AA99F`）<br>**预设 C（`Flexoki Amber`）**：`#1C1B1A` 暖炭底 + 赤陶琥珀橙（`#DA702C`）+ 去蓝光代码高亮 |

## 选型建议（个人主观推荐）

- **日常主力推荐（明亮室内 + `google-ai-studio-light` 默认 `Classic`）**：AI Studio 属于典型的重度 Prompt 调试与大段 Markdown / 代码阅读工作台；个人最推荐在**环境光线充足的室内**使用官方正统浅色（`#FFFCF0`），在高密度文本锐度与全天候专注耐受度上表现最佳。
- **何时开启 `Soft` / `Amber` 变种**：若室内光线偏暗或觉得原版反差略强，可在 Stylus 编辑器中注释掉第 3 节的预设 A，取消预设 B（`Soft`）或预设 C（`Amber` 低蓝光）的注释并保存。
- **关于深色版（`google-ai-studio-dark`）**：个人体验上，深色背景对于长文抗疲劳不如浅色系，建议主要在 **OLED 显示器**（省电与防烧屏，默认 `Classic Dark #100F0F` 契合像素级黑场）或**环境照度实在不足**的场景下使用（条件允许仍建议开灯保持房间明亮）。

## 安装与使用

1. 在浏览器中安装用户样式管理扩展 **[Stylus](https://github.com/openstyles/stylus)**（Chrome / Edge / Firefox）。
2. 按需点击下方 GitHub Raw 直链一键安装（也可两个都装，平时在 Stylus 面板单选切换）：
   - ☀️ **[安装浅色版 `google-ai-studio-light.user.css`（GitHub Raw）](https://raw.githubusercontent.com/Hagosaix/flexoki-scraps/main/google-ai-studio/google-ai-studio-light.user.css)**
   - 🌙 **[安装深色版 `google-ai-studio-dark.user.css`（GitHub Raw）](https://raw.githubusercontent.com/Hagosaix/flexoki-scraps/main/google-ai-studio/google-ai-studio-dark.user.css)**
3. **配合建议**：启用浅色脚本时建议将 AI Studio 设置中的界面主题设为 **Light**，启用深色脚本时设为 **Dark**，使未受 CSS 接管的原生图标资源匹配底色。

---

<a id="english"></a>

## English

Unofficial [Flexoki](https://stephango.com/flexoki) Light & Dark UserCSS overrides (`v0.1.0`) for **Google AI Studio (`aistudio.google.com`)**. Covers the v4 stage & prompt composer (`--v4-*`), v3 panels & orchestrator bubbles (`--color-v3-*`), GFM Markdown alerts, Search Grounding chips, Angular Material M2/M3 (`--mat-*`), and Highlight.js syntax highlighting—100% unified with the [Antigravity App theme bundle](../antigravity-app-2.42).

*(For general background on Flexoki and visual fatigue ergonomics, see the [root README](../README.md).)*

### Files & Built-in Variants (Objective Specs)

Light and Dark modes ship as two independent `.user.css` scripts so you can toggle cleanly from the Stylus popup (enable only one at a time):

| File | Default Preset (Preset A · `Classic`) | Optional Presets (Comment Toggle in Section 3) |
| :--- | :--- | :--- |
| [`google-ai-studio-light.user.css`](./google-ai-studio-light.user.css) | **Official Classic Light**: `Paper (#FFFCF0)` stage + `#F2F0E5` sidebar/composer/code + Fountain-Pen Blue (`#205EA6`) + AGY `600`-scale syntax inks | **Preset B (`Flexoki Soft`)**: `#F2F0E5` parchment stage + Cyan Jade (`#1C6C66`)<br>**Preset C (`Flexoki Amber`)**: `#F2F0E5` parchment + Terracotta (`#9D4310`) + low-blue-light syntax |
| [`google-ai-studio-dark.user.css`](./google-ai-studio-dark.user.css) | **Official Classic Dark**: `Black (#100F0F)` OLED-friendly stage + `#1C1B1A` sidebar/composer/code + Fountain-Pen Blue (`#4385BE`) + AGY `400`-scale syntax inks | **Preset B (`Flexoki Soft`)**: `#1C1B1A` anti-halation slate stage + `#100F0F` recessed sidebar + Cyan (`#3AA99F`)<br>**Preset C (`Flexoki Amber`)**: `#1C1B1A` slate + Terracotta (`#DA702C`) + low-blue-light syntax |

### Selection Guide (Personal Recommendation)

- **Recommended Daily Driver — Well-Lit Room + `google-ai-studio-light` (`Classic`)**: For prolonged prompt engineering and dense Markdown/code inspection, official Classic Flexoki Light (`#FFFCF0`) in a well-lit room offers the best balance between text sharpness and all-day reading stamina.
- **When to Switch to `Soft` or `Amber`**: If ambient room lighting is dimmer or peak contrast feels strong, edit Section 3 in Stylus to comment out Preset A and uncomment Preset B (`Soft`) or Preset C (`Amber`).
- **On Dark Mode (`google-ai-studio-dark`)**: Subjectively, dark backgrounds fall short of warm light themes for pure long-form reading endurance; I recommend Dark mode primarily for **OLED displays** (where default `Classic Dark #100F0F` maximizes power efficiency and panel lifespan) or **unavoidably dim rooms** (though keeping your workspace well-lit is always better for eye health).

### Installation & Usage

1. Install the **[Stylus](https://github.com/openstyles/stylus)** browser extension (Chrome / Edge / Firefox).
2. Click the GitHub Raw links below for one-click installation (if installing both, keep only one enabled at a time in Stylus):
   - ☀️ **[Install Light — `google-ai-studio-light.user.css` (GitHub Raw)](https://raw.githubusercontent.com/Hagosaix/flexoki-scraps/main/google-ai-studio/google-ai-studio-light.user.css)**
   - 🌙 **[Install Dark — `google-ai-studio-dark.user.css` (GitHub Raw)](https://raw.githubusercontent.com/Hagosaix/flexoki-scraps/main/google-ai-studio/google-ai-studio-dark.user.css)**
3. **Tip**: Match AI Studio's native theme setting (**Light** or **Dark**) to whichever script you enable for clean unstyled SVG icon blending.
