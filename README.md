# flexoki-scraps — Flexoki 纸墨护眼主题自用归档集

**[简体中文](#简体中文) | [English](#english)**

---

<a id="简体中文"></a>

个人自用与调校的 **[Flexoki](https://stephango.com/flexoki) 纸墨风护眼与低脑力疲劳主题存档库**。用于统一日常主力开发、写作与 AI 协同工具的纸墨色温，减少长时间盯屏带来的视觉酸胀与注意力损耗。

**建库动机**：虽然 [Flexoki 官方源仓库](https://github.com/kepano/flexoki)与开源社区中已有不少成熟的软件主题移植（例如 Typora 等工具的社区版 Flexoki 配色已相当完善，本人日常直接使用，仅在本库归档配套叠加载入的 `base.user.css` 宽屏与字体补丁），但仍有不少高频使用的软件——尤其是各类新兴 AI 客户端与 Web 工作台——缺乏现成的 Flexoki 配色。本仓库专门用于归档这些**官方与社区尚未覆盖、由个人顺手调校的自用主题与排版补丁**；如果你正在寻找其他主流编辑器或终端的适配，也推荐先去 Flexoki 官方源仓库翻阅。

> [!NOTE]
> **非官方声明与维护说明（Disclaimer）**
> - 本仓库仅为**个人自用配置备份（"Works on my machine"）**，按原样（AS-IS）开源分享，供朋友与路人按需取用。
> - 网页前端与客户端上游 UI 改版频繁，随时可能导致部分 CSS 选择器或颜色变量失效；仅在作者日常自用遇到问题时随缘修补，**不承诺任何上游兼容性保障或 Issue 维护支持**（欢迎直接提 PR）。
> - 本项目为第三方非官方衍生适配，与 Flexoki 原作者 Steph Ango 及 Google 等目标软件厂商无任何关联。

---

## 主题导航

| 目录 | 适用软件 / 站点 | 当前收录版本与状态 | 安装与使用 |
| :--- | :--- | :--- | :--- |
| [`./antigravity-app-2.42`](./antigravity-app-2.42) | **Google Antigravity App** (`v2.42.0+` 适配) | `v1.0.0` · 含 `Flexoki` / `Flexoki Soft` / `Flexoki Amber` 明暗成对共 **6 套**主题 | 放入全局插件目录即可启用 → 详见 [子目录说明](./antigravity-app-2.42/README.md) |
| [`./gemini-web`](./gemini-web) | **Google Gemini Web** (`gemini.google.com`) | `v0.1.0` · **含 Light / Dark 双版本**（默认 `Classic`，代码内可切 `Soft` / `Amber` 变种） | 需 [Stylus](https://github.com/openstyles/stylus)：[**安装 Light**](https://raw.githubusercontent.com/Hagosaix/flexoki-scraps/main/gemini-web/gemini-web-light.user.css) · [**安装 Dark**](https://raw.githubusercontent.com/Hagosaix/flexoki-scraps/main/gemini-web/gemini-web-dark.user.css) → [说明](./gemini-web/README.md) |
| [`./google-ai-studio`](./google-ai-studio) | **Google AI Studio** (`aistudio.google.com`) | `v0.1.0` · **含 Light / Dark 双版本**（默认 `Classic`，代码内可切 `Soft` / `Amber` 变种） | 需 [Stylus](https://github.com/openstyles/stylus)：[**安装 Light**](https://raw.githubusercontent.com/Hagosaix/flexoki-scraps/main/google-ai-studio/google-ai-studio-light.user.css) · [**安装 Dark**](https://raw.githubusercontent.com/Hagosaix/flexoki-scraps/main/google-ai-studio/google-ai-studio-dark.user.css) → [说明](./google-ai-studio/README.md) |
| [`./cjk-typography`](./cjk-typography) | **Gemini Web & AI Studio 字体补丁**（可选叠加） | `v0.1.0` · 独立中英混排字体层（`IBM Plex Sans` + `HarmonyOS Sans` / `JetBrains Mono` + `霞鹜文楷`），不改色板与宽度 | 需 [Stylus](https://github.com/openstyles/stylus)：[**一键安装**](https://raw.githubusercontent.com/Hagosaix/flexoki-scraps/main/cjk-typography/cjk-web-typography.user.css)（与配色脚本同时勾选）→ [字体下载与说明](./cjk-typography/README.md) |
| [`./typora`](./typora) | **Typora 宽屏与字体补丁**（可选叠加） | `base.user.css` · `1150px` 宽屏阅读 + 统一中英混排字体栈（配合任意社区版 Flexoki 主题叠加使用） | 放入 Typora `themes/` 目录自动生效 → [说明](./typora/README.md) |

---

## 什么是 Flexoki？

**Flexoki**（名字取自 *Flexible* + *Inky*）是由笔记软件 Obsidian 的 CEO **Steph Ango（Kepano）** 设计的一套开源配色方案，灵感源自**传统印刷墨水与温润纸张**。

市面上绝大多数软件配色，亮色往往是“刺眼的发光纯白”，暗色则是“冰冷发闷的工业灰”或“反差过猛的纯黑”；而代码高亮又常常像霓虹灯一样五颜六色。Flexoki 反其道而行，模拟了真实世界里**墨水渗入暖色纸张**的自然质感：
- **底色带温度**：亮色如自然光下的象牙暖纸，暗色如细腻温润的磨砂黑砚台。
- **彩色克制不跳脱**：所有的红、橙、绿、青、蓝都像矿物颜料与钢笔墨水一样柔和内敛，长时间阅读也不会抢走正文的注意力。

## 为什么看久了屏幕会“脑力疲劳”？

很多人以为眼睛酸胀、越看脑子越木只是因为“屏幕太亮”，其实真正消耗大脑精力的隐形元凶主要有三个：

1. **暗色模式下的“光晕重影（Halation）”**：在接近纯黑的背景上显示高亮白字时，人眼瞳孔为了适应黑底会自然放大，景深随之变浅，亮字边缘就会在视网膜上散射出微弱虚影（有轻微散光的人体会尤深）。盯几行字再移开视线，眼前常会留下一道道“斑马纹残影”，大脑必须持续耗能去补偿边缘清晰度。
2. **纯白亮色下的“灯箱效应（Glare）”**：实体书看一整天也不容易累，因为纸张只是温和地漫反射环境光；而普通纯白（`#FFFFFF`）屏幕背景就像直接盯着一块发光灯箱，过高的黑白极限反差会让眼部肌肉长期处于紧绷收缩状态。相反，当亮色背景压去刺眼白光峰值、回落到暖纸色温区间时，“浅底深字”的正极性显示反而能让瞳孔在明亮室内保持自然微缩，获得更清晰的成像景深与更低的阅读负担。
3. **高饱和色彩与冷蓝光干扰**：刺眼的冷蓝光和高饱和彩色会迫使眼球在不同波长的颜色间频繁微调焦点，尤其在夜晚容易持续刺激神经亢奋，造成“身体很累但精神紧绷”的疲劳感。

## 关于配色选型与个人推荐

### 1. 收录变种的客观定位
本仓库内三款工具的主题配色与代码语法高亮均采用统一的 Flexoki 三档架构（网页端默认启用官方原版，可通过顶部注释一键切换另外两档变种）：
- **`Flexoki`（官方正统配色）**：忠实还原官方标准的暖白纸张 `Paper (#FFFCF0)` 与深墨黑 `Black (#100F0F)`，搭配钢笔蓝强调色与 600 / 400 阶矿物墨水代码高亮，具备干脆利落的纸质印刷反差。
- **`Flexoki Soft`（低反差柔和变种）**：压低亮底至旧书羊皮暖纸（`#F2F0E5`）、微提暗底至暖炭砚色（`#1C1B1A`，侧栏下沉至 `#100F0F`），搭配松石青墨点缀，进一步收敛明暗峰值对比度。
- **`Flexoki Amber`（低蓝光暖烛变种）**：沿用 `Soft` 的柔和底色，并将 UI 交互色与高频代码语法高亮中的冷蓝、冷青色全面转向赤陶橙、琥珀金与橄榄绿，降低短波蓝光比例。

### 2. 个人使用体验与主观推荐
- **首选推荐：明亮室内 + 官方正统浅色（`Flexoki Light #FFFCF0`）**  
  就我个人的长期使用体验而言，最推荐在**环境光线充足的室内**使用 **Flexoki 官方正统浅色配色**，能够在视觉舒适度、文字清晰度与最大化可持续工作时间之间取得最佳均衡。特别是在高频与 AI 协同工作时，每天难免需要长时间、大面积地阅读高密度的 Markdown 排版文本与代码，正统纸墨浅色的专注度与耐疲劳表现最为稳健。
- **何时尝试变种配色**：如果部分朋友所处的环境光线亮度不足，或者个人视觉与显示器特性对正统 `#FFFCF0` 纸色仍感到些许刺激，可以尝试 `Flexoki Soft` 或 `Flexoki Amber` 等变种配色。
- **关于深色背景（Dark Mode）**：同样基于个人主观体验，单就长时间文字阅读的“抗疲劳”表现而言，深色系整体不如浅色系。个人仅建议在 **OLED 屏幕设备**（出于节能与延长面板使用寿命的考量）或**环境亮度实在严重不足**的场景下启用深色背景——当然，为了长远的用眼健康，条件允许时还是建议尽量开灯让房间明亮一些。

---

## 致谢与官方色板导航

本仓库仅存放各软件的自用主题存档，不单独重复存储基础色板文件。如需查阅完整的官方色值定义、设计哲学或官方主题生态，请直接前往原作者 **Steph Ango (Kepano)** 的官方页面与源仓库：

- **Flexoki 官方主页与色板规范**：[https://stephango.com/flexoki](https://stephango.com/flexoki)
- **Flexoki 官方开源仓库**：[https://github.com/kepano/flexoki](https://github.com/kepano/flexoki)

致敬并感谢 Steph Ango 为开源社区带来如此温润、克制且经得起长时间凝视的色彩体系。

## 许可证（License）

本仓库内的主题适配配置与 CSS 补丁基于 [MIT License](./LICENSE) 开源（`Copyright (c) 2026 Eiscy (Hagosaix)`）。原始 Flexoki 色彩方案版权归 Steph Ango 所有（MIT License）。

---

<a id="english"></a>

## English

A personal archive of unofficial **[Flexoki](https://stephango.com/flexoki) eye-care and low-cognitive-fatigue themes** across daily development, writing, and AI collaboration tools—unifying screen workspaces under warm paper-and-ink tones.

**Motivation**: While the [official Flexoki repository](https://github.com/kepano/flexoki) and community ecosystems already offer polished ports for many popular apps (for instance, existing community Flexoki color themes for Typora work great out of the box, so only a companion `base.user.css` layout & typography overlay is archived here), plenty of daily tools—especially newer AI desktop clients and web workbenches—still lack Flexoki support. This repository archives personal ports and orthogonal typography overlays built to fill those gaps. If you are looking for themes for mainstream editors or terminals, be sure to check the official upstream Flexoki repository first.

> [!NOTE]
> **Disclaimer & Maintenance Model**
> - This repository is a **personal backup ("Works on my machine")**, shared **AS-IS** for friends and passersby.
> - Upstream web frontends and desktop apps update their DOM/tokens frequently and may break custom overrides at any time. Fixes happen only when I personally run into them—**no upstream compatibility guarantees or active Issue support** (PRs are always welcome).
> - Unofficial community ports; not affiliated with Steph Ango, Google, or any target software vendors.

### Included Ports

| Directory | Target App / Site | Version & Scope | Install / Usage |
| :--- | :--- | :--- | :--- |
| [`./antigravity-app-2.42`](./antigravity-app-2.42) | **Google Antigravity App** (`v2.42.0+`) | `v1.0.0` · **6 themes** (`Flexoki`, `Flexoki Soft`, `Flexoki Amber` in Dark & Light pairs) | Copy to global plugins directory → See [README](./antigravity-app-2.42/README.md) |
| [`./gemini-web`](./gemini-web) | **Google Gemini Web** (`gemini.google.com`) | `v0.1.0` · **Light & Dark UserCSS** (`Classic` default + `Soft` / `Amber` presets) | [Stylus](https://github.com/openstyles/stylus): [**Install Light**](https://raw.githubusercontent.com/Hagosaix/flexoki-scraps/main/gemini-web/gemini-web-light.user.css) · [**Install Dark**](https://raw.githubusercontent.com/Hagosaix/flexoki-scraps/main/gemini-web/gemini-web-dark.user.css) · [README](./gemini-web/README.md) |
| [`./google-ai-studio`](./google-ai-studio) | **Google AI Studio** (`aistudio.google.com`) | `v0.1.0` · **Light & Dark UserCSS** (`Classic` default + `Soft` / `Amber` presets) | [Stylus](https://github.com/openstyles/stylus): [**Install Light**](https://raw.githubusercontent.com/Hagosaix/flexoki-scraps/main/google-ai-studio/google-ai-studio-light.user.css) · [**Install Dark**](https://raw.githubusercontent.com/Hagosaix/flexoki-scraps/main/google-ai-studio/google-ai-studio-dark.user.css) · [README](./google-ai-studio/README.md) |
| [`./cjk-typography`](./cjk-typography) | **Gemini Web & AI Studio Typography** *(Optional Overlay)* | `v0.1.0` · Standalone CJK/Latin font stack (`IBM Plex Sans` + `HarmonyOS Sans` / `JetBrains Mono` + `LXGW WenKai`), zero color or width changes | [Stylus](https://github.com/openstyles/stylus): [**Install Patch**](https://raw.githubusercontent.com/Hagosaix/flexoki-scraps/main/cjk-typography/cjk-web-typography.user.css) (stack with color theme) · [Fonts & README](./cjk-typography/README.md) |
| [`./typora`](./typora) | **Typora Wide Layout & Typography** *(Optional Overlay)* | `base.user.css` · `1150px` canvas + unified CJK/Latin font stack (stacks onto any community Flexoki theme) | Copy to Typora `themes/` folder · [README](./typora/README.md) |

### What is Flexoki & Why Does Screen Reading Cause Cognitive Fatigue?

Created by **Steph Ango (Kepano, CEO of Obsidian)**, **Flexoki** (*Flexible* + *Inky*) is an open-source color scheme inspired by **traditional printing inks on warm paper**, replacing harsh pure-white backgrounds, sterile cool-gray dark modes, and neon syntax colors with warm paper tones and mineral-like inks.

Three often-overlooked optical factors drive eye strain and mental fatigue during long screen sessions:
1. **Halation in Dark Mode**: Bright white text on near-black backgrounds causes the pupil to dilate, reducing depth of field and scattering light into blurry halos and striped retinal afterimages (especially noticeable with mild astigmatism), forcing the brain to expend extra effort resolving character edges.
2. **Lightbox Glare on Pure White**: Physical books reflect ambient light gently, whereas pure `#FFFFFF` screens act like staring into a lightbox. However, once peak white glare is softened to warm paper tones, **positive polarity (dark ink on light paper)** in a well-lit room keeps the pupil naturally constricted—yielding sharper visual acuity, minimal aberrations, and lower reading effort.
3. **High Saturation & Cool Blue Wavelengths**: Oversaturated UI accents and short-wavelength blue light force constant chromatic refocusing and overstimulate visual alertness late at night.

### Color Selection & Personal Recommendations

1. **Objective Overview of Variants** (unified across all three ports, including code syntax highlighting):
   - **`Flexoki` (Official Classic)**: Faithful implementation of upstream `Paper (#FFFCF0)` and `Black (#100F0F)` with fountain-pen blue accents and 600/400-scale syntax inks for crisp print-like contrast.
   - **`Flexoki Soft` (Reduced Contrast)**: Trims peak contrast (`#F2F0E5` parchment light / `#1C1B1A` slate dark with `#100F0F` recessed sidebars) paired with cyan-jade accents.
   - **`Flexoki Amber` (Low-Blue-Light)**: Uses the softened surfaces of `Soft` while shifting cool blue/cyan UI and high-frequency syntax tokens to warm terracotta, amber gold, and olive green.
2. **Subjective Experience & Recommendation**:
   - **Top Pick — Well-Lit Room + Official Classic Light (`#FFFCF0`)**: From personal daily experience, **official Classic Flexoki Light in a well-lit room** strikes the best balance between reading clarity, visual comfort, and sustained productive hours—especially during AI-assisted workflows that involve reading large volumes of dense Markdown prose and code blocks.
   - **When to Try Variants**: If your room lighting is relatively dim, or if `#FFFCF0` still feels slightly bright on your display, try softened variants like `Flexoki Soft` or `Flexoki Amber`.
   - **On Dark Mode**: Subjectively, dark backgrounds fall short of warm light themes when it comes to pure long-form anti-fatigue reading. I primarily reserve Dark Mode for **OLED displays** (for power efficiency and panel longevity) or **unavoidably low-light environments** (though for eye health, keeping your room well-lit is always recommended).

### Credits & Upstream Palette Reference

This repository stores only personal app theme ports and does not duplicate base palette specification files. For official color values, design notes, and official ports, please visit **Steph Ango's (Kepano)** upstream sources:
- **Official Flexoki Website**: [https://stephango.com/flexoki](https://stephango.com/flexoki)
- **Official Flexoki Repository**: [https://github.com/kepano/flexoki](https://github.com/kepano/flexoki)

With gratitude and respect to Steph Ango for crafting and open-sourcing Flexoki.

### License

Theme configurations and CSS overrides in this repository are released under the [MIT License](./LICENSE) (`Copyright (c) 2026 Eiscy (Hagosaix)`). Original Flexoki color palette by Steph Ango (MIT License).
