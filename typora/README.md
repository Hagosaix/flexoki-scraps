# Typora Layout & CJK Typography Patch (`base.user.css`)

**[简体中文](#简体中文) | [English](#english)**

---

<a id="简体中文"></a>

适用于 **Typora** 的全局宽屏阅读与中英混排字体补丁（[`base.user.css`](./base.user.css)）。

**定位说明**：开源社区与 Typora 官方主题库中已有相当成熟的 **Flexoki 配色主题**，因此本仓库不重复造配色的轮子；本目录提供的是利用 Typora 原生 `base.user.css` 全局钩子机制的**正交叠加补丁**——你可以在 Typora 中自由选用任意社区版 Flexoki（或其他浅色/深色）主题，放入本文件后即可在不改动原主题任何色值的前提下，一次性完成**编辑区拓宽**与**中英混排字体统一**。

## 补丁调整项

1. **大屏编辑区与源码模式拓宽**：
   - 将默认偏窄的 `#write` 正文区与 `#typora-source .CodeMirror-lines` 源码行宽上限拓宽至 `1150px`；
   - 正文字号微调至 `16.5px`，配合 `1.75` 行高，防止宽屏长行阅读时视线串行。
2. **中英混排字体栈统一（对齐 [`cjk-typography`](../cjk-typography)）**：
   - **正文、全层级标题（`h1`–`h6`，统一 `600` 半粗体）与侧边栏**：`IBM Plex Sans`（西文）+ `HarmonyOS Sans SC`（中文高密度效率流），附完整跨平台无衬线回退链。
   - **行内代码、围栏代码块（`.md-fences`）与源码模式**：`JetBrains Mono`（西文代码）+ `LXGW WenKai Mono Screen / Screen`（中文注释区分），并针对 `.md-fences > .CodeMirror` 及导出 PDF/HTML 时的 `pre > code` 做了嵌套字号保护（外层 `0.9em`、内层 `1em`），避免相对单位二次累乘缩水。

## 字体准备与安装路径

1. **安装推荐字体**：请参考 [`../cjk-typography/README.md`](../cjk-typography/README.md) 中的**官方下载渠道表**，将所需字体安装至操作系统。
2. **安装任意 Flexoki 主题**：在 Typora **偏好设置 > 外观 > 获取主题**（或社区仓库）中下载并启用你喜欢的 Flexoki 主题。
3. **放入本补丁**：将本目录下的 [`base.user.css`](./base.user.css) 复制到 Typora 主题目录（若已有 `base.user.css`，可将内容追加合并），重启 Typora 即可自动叠加生效：
   - **Windows**: `%APPDATA%\Typora\themes\base.user.css`（也可在 Typora **偏好设置 > 外观 > 打开主题文件夹** 一键直达）
   - **macOS**: `~/Library/Application Support/abnerworks.Typora/themes/base.user.css`
   - **Linux**: `~/.config/Typora/themes/base.user.css`

---

<a id="english"></a>

## English

Global wide-canvas and CJK/Latin typography overlay ([`base.user.css`](./base.user.css)) for **Typora**.

**Scope**: Since polished community Flexoki color themes already exist for Typora, this directory provides an **orthogonal overlay patch** leveraging Typora's native `base.user.css` global hook—automatically stacking on top of any installed Flexoki (or other) theme without modifying its color palette.

### What It Adjusts

1. **Wider Reading & Source Canvas**: Expands `#write` and `#typora-source .CodeMirror-lines` `max-width` to `1150px` with `16.5px` body size and `1.75` line-height to prevent line-tracking fatigue on wide monitors.
2. **Unified Font Stacks** (aligned with [`cjk-typography`](../cjk-typography)):
   - **Prose, `h1`–`h6` Headings (`600` weight), and Sidebar**: `IBM Plex Sans` + `HarmonyOS Sans SC` with cross-platform CJK sans-serif fallbacks.
   - **Inline Code, Fenced Blocks (`.md-fences`), and Source Mode**: `JetBrains Mono` + `LXGW WenKai Mono Screen / Screen` at `0.9em`, with nested `.CodeMirror` / `pre > code` locked to `1em` to prevent double `em` shrinkage in both live editing and PDF/HTML exports.

### Setup

1. **Install Fonts**: Download and install the recommended fonts from the official links listed in [`../cjk-typography/README.md`](../cjk-typography/README.md).
2. **Place `base.user.css`**: Copy [`base.user.css`](./base.user.css) into your Typora themes folder (**Preferences > Appearance > Open Theme Folder**) alongside your chosen Flexoki theme, then restart Typora:
   - **Windows**: `%APPDATA%\Typora\themes\base.user.css`
   - **macOS**: `~/Library/Application Support/abnerworks.Typora/themes/base.user.css`
   - **Linux**: `~/.config/Typora/themes/base.user.css`
