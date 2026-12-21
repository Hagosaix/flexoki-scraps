# Flexoki Themes for Google Gemini Web

**[简体中文](#简体中文) | [English](#english)**

---

<a id="简体中文"></a>

适用于 **Google Gemini 网页版（`gemini.google.com`）** 的非官方 Flexoki 纸墨护眼 UserCSS 样式包（`v0.1.0`）。提供相互独立的**浅色（Light）**与**深色（Dark）**两套脚本，全面接管 `--gem-sys-color--*`、`--lumi-sys-color--*`、`--bard-color-*`、Angular Material（`--mat-*`）及代码块 Highlight.js 语法高亮，色彩与代码高亮体系与本库 [Antigravity App 主题](../antigravity-app-2.42) 完全统一。

*(关于 Flexoki 设计背景与屏幕视觉疲劳原理，详见仓库根目录 [总 README](../README.md)。)*

## 文件与内置变种说明（客观特性）

本目录拆分为两个独立的 `.user.css` 文件，互不干扰（可在 Stylus 弹出菜单中随时勾选切换，注意同一时间仅启用其中一个）：

| 文件 | 默认预设（预设 A · `Classic`） | 代码内可选变种（第 3 节注释切换） |
| :--- | :--- | :--- |
| [`gemini-web-light.user.css`](./gemini-web-light.user.css) | **官方正统浅色**：`Paper (#FFFCF0)` 主画布 + `#F2F0E5` 侧栏/代码块 + 钢笔蓝（`#205EA6`）+ AGY 原版 `600` 阶代码高亮 | **预设 B（`Flexoki Soft`）**：`#F2F0E5` 羊皮纸低反差画布 + 松石青（`#1C6C66`）<br>**预设 C（`Flexoki Amber`）**：`#F2F0E5` 羊皮纸底 + 赤陶暖橘（`#9D4310`）+ 去蓝光代码高亮 |
| [`gemini-web-dark.user.css`](./gemini-web-dark.user.css) | **官方正统深色**：`Black (#100F0F)` 纯墨画布（OLED 友好）+ `#1C1B1A` 侧栏/代码块 + 钢笔蓝（`#4385BE`）+ AGY 原版 `400` 阶代码高亮 | **预设 B（`Flexoki Soft`）**：`#1C1B1A` 暖炭抗光晕画布 + `#100F0F` 下沉侧栏 + 松石青（`#3AA99F`）<br>**预设 C（`Flexoki Amber`）**：`#1C1B1A` 暖炭底 + 赤陶琥珀橙（`#DA702C`）+ 去蓝光代码高亮 |

## 选型建议（个人主观推荐）

- **日常主力推荐（明亮室内 + `gemini-web-light` 默认 `Classic`）**：在与 Gemini 协同工作、长时间大面积阅读 Markdown 回复与代码时，个人最推荐在**环境光线充足的室内**使用官方正统浅色（`#FFFCF0`），清晰度与持久耐疲劳度最为均衡。
- **何时开启 `Soft` / `Amber` 变种**：若环境光线偏暗或觉得 `#FFFCF0` / `#100F0F` 反差略强，可在 Stylus 编辑器中注释掉第 3 节的预设 A，取消预设 B（`Soft`）或预设 C（`Amber` 低蓝光）的注释并保存。
- **关于深色版（`gemini-web-dark`）**：个人体验上，深色背景对于长文抗疲劳不如浅色系，建议主要在 **OLED 显示器**（省电与防烧屏，默认 `Classic Dark #100F0F` 可最大化发挥 OLED 像素级控光）或**环境照度实在不足**的场景下切换使用（条件允许仍建议开灯保持室内明亮）。

## 安装与使用

1. 在浏览器中安装用户样式管理扩展 **[Stylus](https://github.com/openstyles/stylus)**（Chrome / Edge / Firefox）。
2. 按需点击下方 GitHub Raw 直链一键安装（也可两个都装，平时在 Stylus 面板单选切换）：
   - ☀️ **[安装浅色版 `gemini-web-light.user.css`（GitHub Raw）](https://raw.githubusercontent.com/Hagosaix/flexoki-scraps/main/gemini-web/gemini-web-light.user.css)**
   - 🌙 **[安装深色版 `gemini-web-dark.user.css`（GitHub Raw）](https://raw.githubusercontent.com/Hagosaix/flexoki-scraps/main/gemini-web/gemini-web-dark.user.css)**
3. **配合建议**：启用浅色脚本时建议将 Gemini 网页端自带外观设为 **Light**，启用深色脚本时设为 **Dark**，使未受 CSS 接管的内联位图图标获得最自然的融合度。

---

<a id="english"></a>

## English

Unofficial [Flexoki](https://stephango.com/flexoki) Light & Dark UserCSS overrides (`v0.1.0`) for **Google Gemini Web (`gemini.google.com`)**. Covers `--gem-sys-color--*`, `--lumi-sys-color--*`, `--bard-color-*`, Angular Material (`--mat-*`), and Highlight.js syntax highlighting—100% unified with the [Antigravity App theme bundle](../antigravity-app-2.42).

*(For general background on Flexoki and visual fatigue ergonomics, see the [root README](../README.md).)*

### Files & Built-in Variants (Objective Specs)

Light and Dark modes ship as two independent `.user.css` scripts so you can toggle cleanly from the Stylus popup (enable only one at a time):

| File | Default Preset (Preset A · `Classic`) | Optional Presets (Comment Toggle in Section 3) |
| :--- | :--- | :--- |
| [`gemini-web-light.user.css`](./gemini-web-light.user.css) | **Official Classic Light**: `Paper (#FFFCF0)` canvas + `#F2F0E5` sidebar/code + Fountain-Pen Blue (`#205EA6`) + AGY `600`-scale syntax inks | **Preset B (`Flexoki Soft`)**: `#F2F0E5` parchment canvas + Cyan Jade (`#1C6C66`)<br>**Preset C (`Flexoki Amber`)**: `#F2F0E5` parchment + Terracotta (`#9D4310`) + low-blue-light syntax |
| [`gemini-web-dark.user.css`](./gemini-web-dark.user.css) | **Official Classic Dark**: `Black (#100F0F)` OLED-friendly canvas + `#1C1B1A` sidebar/code + Fountain-Pen Blue (`#4385BE`) + AGY `400`-scale syntax inks | **Preset B (`Flexoki Soft`)**: `#1C1B1A` anti-halation slate canvas + `#100F0F` recessed sidebar + Cyan (`#3AA99F`)<br>**Preset C (`Flexoki Amber`)**: `#1C1B1A` slate + Terracotta (`#DA702C`) + low-blue-light syntax |

### Selection Guide (Personal Recommendation)

- **Recommended Daily Driver — Well-Lit Room + `gemini-web-light` (`Classic`)**: For reading long, Markdown-dense AI responses all day, official Classic Flexoki Light (`#FFFCF0`) in a well-lit room offers the best balance of clarity and sustained visual endurance.
- **When to Switch to `Soft` or `Amber`**: If ambient lighting is dimmer or extreme contrast bothers your eyes, edit Section 3 in Stylus to comment out Preset A and uncomment Preset B (`Soft`) or Preset C (`Amber`).
- **On Dark Mode (`gemini-web-dark`)**: Subjectively, dark backgrounds fall behind warm light paper for pure reading endurance; I recommend Dark mode primarily for **OLED displays** (where default `Classic Dark #100F0F` saves power and panel lifespan) or **unavoidably dim rooms** (though keeping your workspace well-lit is healthier for your eyes).

### Installation & Usage

1. Install the **[Stylus](https://github.com/openstyles/stylus)** browser extension (Chrome / Edge / Firefox).
2. Click the GitHub Raw links below for one-click installation (if installing both, keep only one enabled at a time in Stylus):
   - ☀️ **[Install Light — `gemini-web-light.user.css` (GitHub Raw)](https://raw.githubusercontent.com/Hagosaix/flexoki-scraps/main/gemini-web/gemini-web-light.user.css)**
   - 🌙 **[Install Dark — `gemini-web-dark.user.css` (GitHub Raw)](https://raw.githubusercontent.com/Hagosaix/flexoki-scraps/main/gemini-web/gemini-web-dark.user.css)**
3. **Tip**: Match Gemini Web's native appearance setting (**Light** or **Dark**) to whichever script you enable for seamless icon blending.
