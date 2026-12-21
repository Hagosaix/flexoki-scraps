# CJK & Latin Typography Patch for Gemini Web & Google AI Studio

**[简体中文](#简体中文) | [English](#english)**

---

<a id="简体中文"></a>

适用于 **Google Gemini 网页版（`gemini.google.com`）** 与 **Google AI Studio（`aistudio.google.com`）** 的独立中英混排字体补丁（`v0.1.0`）。

**正交解耦设计**：本补丁只接管 `font-family` 字体栈，**不修改任何颜色变量，也不改动页面原本的布局宽度与字号间距**。可在 Stylus 中与本仓库的 [`gemini-web`](../gemini-web) 和 [`google-ai-studio`](../google-ai-studio) 配色脚本**同时勾选叠加加载**——不需要换字体的用户仅安装配色脚本即可，互不污染。

## 字体栈配置与设计考量

| 作用域 | 字体回退栈（西文优先 → 中文匹配 → 系统兜底） | 设计目的 |
| :--- | :--- | :--- |
| **界面与对话正文**<br>(`--fx-font-sans`) | `"IBM Plex Sans"` → `"Inter"` → `"HarmonyOS Sans SC"` → `"Source Han Sans SC"` → 系统无衬线兜底 | `IBM Plex Sans` 兼具人文笔触与工程师克制感；搭配屏幕灰度与字面率调优出色的 `HarmonyOS Sans SC`，适合高密度 AI 问答扫读。 |
| **代码块与在线编辑器**<br>(`--fx-font-mono`) | `"JetBrains Mono"` → `"LXGW WenKai Mono Screen"` → `"LXGW WenKai Screen"` → 系统等宽兜底 | 代码标识符保持 `JetBrains Mono` 锐利等宽；代码内中文注释与字符串由**霞鹜文楷屏幕版**接管，一眼区分代码逻辑与自然语言注释。 |

- **防破损隔离**：底层接管 Angular Material（M2/M3 `--mat-*`）、Gemini（`--gem-sys-*` / `--lumi-*`）与 AI Studio（`--v4-*`）排版变量，并通过排他选择器严格豁免 `Google Symbols`、`Material Symbols`、`Codicon`、`mat-icon` 等连字图标以及 `.katex` / `mjx-container` 数学公式子树，杜绝图标变英文单词乱码或公式符号错位。

## 推荐安装字体与官方下载渠道

出于开源许可证合规（如 `HarmonyOS Sans` 协议禁止独立打包再分发字库文件）及保持 Git 仓库轻量化的考量，**本仓库不捆绑任何二进制字体文件**。建议从以下官方渠道下载并安装至本地操作系统（本地字体不受网页 CSP `font-src` 策略限制，零加载延迟）：

| 字体名称 | 角色 | 授权协议 | 官方下载直链与选包说明 |
| :--- | :--- | :--- | :--- |
| **IBM Plex Sans** | 主力西文无衬线 | SIL OFL 1.1 | [GitHub Releases](https://github.com/IBM/plex/releases)（下载 `TrueType.zip` 解压安装 `IBM-Plex-Sans`）或 [Google Fonts](https://fonts.google.com/specimen/IBM+Plex+Sans) |
| **HarmonyOS Sans SC**<br>*(鸿蒙黑体)* | 主力中文无衬线 | 华为专有免费许可 | [华为开发者联盟 · 设计资源](https://developer.huawei.com/consumer/cn/design/resource/)（页内找到 **HarmonyOS Sans 字体** 下载官方包，安装 `HarmonyOS_Sans_SC`） |
| **JetBrains Mono** | 主力西文代码等宽 | SIL OFL 1.1 | [GitHub Releases](https://github.com/JetBrains/JetBrainsMono/releases) 或 [官方网站](https://www.jetbrains.com/lp/mono/) |
| **LXGW WenKai Screen**<br>*(霞鹜文楷屏幕阅读版)* | 代码内中文注释混排 | SIL OFL 1.1 | [LxgwWenKai-Screen Releases](https://github.com/lxgw/LxgwWenKai-Screen/releases)（推荐同时安装等宽版 `LXGWWenKaiMonoScreen.ttf` 与常规版 `LXGWWenKaiScreen.ttf`） |
| **Inter** *(可选备选)* | 西文无衬线回退 | SIL OFL 1.1 | [GitHub Releases](https://github.com/rsms/inter/releases) 或 [官方网站](https://rsms.me/inter/) |
| **Source Han Sans SC** *(可选备选)* | 思源黑体中文回退 | SIL OFL 1.1 | [GitHub Releases](https://github.com/adobe-fonts/source-han-sans/releases)（底部 Assets 选简体单语包 `09_SourceHanSansSC.zip`） |

*(注：即使未安装完上述全部字体，CSS 回退链也会平滑降级至已安装的备选字体及系统原生 `PingFang SC` / `Microsoft YaHei`，不会塌陷为点阵中易宋体。)*

## 安装与叠加使用

1. 安装浏览器扩展 **[Stylus](https://github.com/openstyles/stylus)**（Chrome / Edge / Firefox）。
2. 点击下方直链一键安装（**单份脚本同时覆盖 Gemini Web 与 Google AI Studio 两站**）：
   - 🔤 **[安装双站字体补丁 `cjk-web-typography.user.css`（GitHub Raw）](https://raw.githubusercontent.com/Hagosaix/flexoki-scraps/main/cjk-typography/cjk-web-typography.user.css)**
3. 在 Stylus 面板中保持本脚本与对应的 Flexoki 配色脚本（Light 或 Dark）**同时处于勾选状态**即可。

---

<a id="english"></a>

## English

Standalone CJK & Latin typography UserCSS overlay (`v0.1.0`) for **Google Gemini Web (`gemini.google.com`)** and **Google AI Studio (`aistudio.google.com`)**.

**Orthogonal Overlay Design**: This script strictly overrides `font-family` stacks without touching any color tokens, page widths, or spacing metrics. Enable it in **Stylus** alongside [`gemini-web`](../gemini-web) and [`google-ai-studio`](../google-ai-studio) Flexoki color themes—keeping the base color themes completely clean for users who prefer native fonts.

### Font Stack Architecture

- **UI & Prose (`--fx-font-sans`)**: `"IBM Plex Sans"` → `"Inter"` → `"HarmonyOS Sans SC"` → `"Source Han Sans SC"` → system sans-serif fallbacks.
- **Code & Editors (`--fx-font-mono`)**: `"JetBrains Mono"` → `"LXGW WenKai Mono Screen"` → `"LXGW WenKai Screen"` → system monospace fallbacks (rendering CJK code comments in distinct calligraphic strokes while keeping code tokens sharp).
- **Icon & Math Protection**: Overrides Angular Material M2/M3 (`--mat-*`), Gemini (`--gem-sys-*`), and AI Studio (`--v4-*`) typography tokens while excluding ligature icon fonts (`Google Symbols`, `Material Symbols`, `Codicon`, `mat-icon`) and `.katex` / `mjx-container` math subtrees.

### Official Font Downloads

To respect font redistribution licenses (e.g., Huawei's proprietary license for `HarmonyOS Sans` prohibits stand-alone redistribution) and keep this repository lightweight, **no binary font files are bundled**. Install the fonts locally on your OS from their official sources (local fonts bypass web CSP `font-src` restrictions with zero latency):

- **IBM Plex Sans** (SIL OFL 1.1): [GitHub Releases](https://github.com/IBM/plex/releases) / [Google Fonts](https://fonts.google.com/specimen/IBM+Plex+Sans)
- **HarmonyOS Sans SC** (Huawei Proprietary Free License): [Huawei Developer Design Resources](https://developer.huawei.com/consumer/cn/design/resource/)
- **JetBrains Mono** (SIL OFL 1.1): [GitHub Releases](https://github.com/JetBrains/JetBrainsMono/releases)
- **LXGW WenKai Screen / Mono Screen** (SIL OFL 1.1): [GitHub Releases](https://github.com/lxgw/LxgwWenKai-Screen/releases)
- **Inter** *(Optional Fallback, SIL OFL 1.1)*: [GitHub Releases](https://github.com/rsms/inter/releases)
- **Source Han Sans SC** *(Optional Fallback, SIL OFL 1.1)*: [GitHub Releases](https://github.com/adobe-fonts/source-han-sans/releases) (`09_SourceHanSansSC.zip`)

### Installation

1. Install **[Stylus](https://github.com/openstyles/stylus)**.
2. Click to install (a single script covers both `gemini.google.com` and `aistudio.google.com`):
   - 🔤 **[Install `cjk-web-typography.user.css` (GitHub Raw)](https://raw.githubusercontent.com/Hagosaix/flexoki-scraps/main/cjk-typography/cjk-web-typography.user.css)**
3. Keep it checked alongside your active Flexoki Light or Dark color script in Stylus.
