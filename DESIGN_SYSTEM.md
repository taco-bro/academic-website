# Design System

本文档定义 Weiyuan Liang 个人学术网站的视觉语言、排版规范、组件约束与响应式验收标准。任何页面优化或新功能开发均需严格遵守。

## 1. 设计定位与审美原则

- **核心气质**：简洁、真诚、有个人辨识度的科研个人主页（Personal Academic Editorial，绝不做成正式课题组/机构官网），融合 **Jon Barron** 极简高密度的论文缩略图排版与 **Distill** 式的轻量可爱物理微动画。
- **第一原则——内容优先**：论文成果、物理机理图、数学公式、实验视频与课程笔记是绝对核心，视觉设计只负责提升阅读清晰度与可信度，绝不喧宾夺主。
- **保留真实温度**：保留站长真实的人文质感（如首页实拍双鸽与北欧街景背景图 `assets/media/background.jpg`、自然侧颜肖像 `avatar.jpg`、徒步/摄影/猫等真实兴趣），在严谨学术感与自然亲和力之间保持平衡。
- **反 AI 模板化红线（严禁出现）**：
  - 禁止紫蓝赛博渐变、大面积霓虹发光（neon glow）、无意义的毛玻璃卡片堆砌。
  - 禁止浮夸动效、高频弹跳/视差干扰阅读、假大空营销标语、泛滥的 Emoji 装饰。
  - 禁止无信息量的“数据指标墙”或虚假进度条（如履历页已明确设置 `show_skill_percentage: false`）。
  - 禁止在正文中使用 `<font size=...>`、`<font color=blue>` 等破坏深浅色模式与一致性的旧 HTML 标签。

## 2. 色彩系统（Light / Dark 双模式）

站点默认跟随系统外观（`appearance.mode: system`），并支持导航栏手动切换（`show_theme_chooser: true`）。所有自定义颜色与组件必须同时在浅色与深色模式下通过可读性验证。

| 语义角色 | 浅色模式（Light） | 深色模式（Dark） | 使用原则 |
| --- | --- | --- | --- |
| 品牌强调色（Primary / `emerald`） | Tailwind `emerald-600` / `emerald-700` (`#059669` / `#047857`) | Tailwind `emerald-400` / `emerald-300` (`#34d399` / `#6ee7b7`) | 克制用于链接、交互焦点、悬停状态与关键操作按钮；避免大面积铺底 |
| 页面底色（Surface） | 纯白 / 极浅中性灰 | 深石板灰（非刺眼纯黑） | 保持长文阅读柔和度，区分主表面与次级卡片/代码块 |
| 正文与层级文字（Ink） | 深灰主文 / 中灰元信息 | 柔和浅灰白主文 / 次级灰元信息 | 正文对比度满足 WCAG AA（≥ 4.5:1），大号标题 ≥ 3:1 |
| 边框与分隔线（Hairline） | 极细低透明度中性线 | 低对比深灰细线 | 优先用留白建立分组，其次才用 `1px` 细线 |
| Hero 暗色遮罩层 | `background.jpg` + 黑色底 + `brightness: 0.6`（强制 `css_class: dark`） | 同左，保持首屏统一氛围 | 保证白色标题、简介与学术图标在实拍照片上清晰可读 |
| 暖色生活点缀（次要） | 琥珀暖色（现有 Hobbies `#eeac02`） | 同色系降饱和调整 | 仅用于生活/爱好类图标或细边框，不作浅底正文文字色 |

## 3. 排版规范（Typography）

- **主站语言**：英文学术写作（`en-us`），搭配物理/流体力学符号与 LaTeX 数学公式。
- **字体栈**：采用三层编辑部字体体系——大标题、区块标题与期刊斜体使用光学衬线体 `Newsreader`（降级 Georgia/serif）；正文与界面保持 `blox-tailwind` 本地内置的 `Inter var` 无衬线体；年份、日期、参数铭牌、BibTeX 与交互式数值读数使用 `JetBrains Mono` 搭配 `font-variant-numeric: tabular-nums`；数学公式由 KaTeX 渲染。
- **标题与语义层级**：
  - 导航栏 Brand：`Weiyuan Liang | Thermoacoustic and flow physics`（保持精炼，避免在窄屏折行成多行拥挤块）。
  - 页面内容严格使用标准 Markdown `##` / `###` 层级，保持清晰字重与上下留白比例。
- **正文可读性与单页字号比例**：
  - 覆写 `blox-tailwind` 在单页模板中默认偏大的 `lg:prose-xl`（`20px` 正文 / `36px` 二级标题），统一收紧为克制的学术阅读尺度：页面主标题 `1.55–1.9rem`、正文 `0.96rem`（行高 `1.72`，单栏宽度 `74ch`）、`H2` `1.28rem`、`H3` `1.06rem`，兼顾科研长文、公式与笔记扫读效率。
  - 论文与报告列表（`layouts/partials/views/citation.html`）采用 Jon Barron 风格双栏网格（桌面端左侧 `192px` `16:10` 视觉缩略图或编辑部铭牌 + 右侧标题、自动高亮本人姓名的作者列表、斜体期刊名、1 句话 TL;DR 与紧凑操作栏），去除多余机构风徽章，支持页面内直接展开 `Abstract` 与一键复制 `BibTeX`。
  - 首页保持个人主页的直接与轻盈（不堆砌 `News` 公告栏），使用自然第一人称个人简介。
  - Notes 页面保持**扁平单列表、不过度细分分类**，使用语义化 `.note-list` / `.note-item`、极淡等宽主题标签 `.note-topic` 与 `.note-pill` 胶囊标签，字号紧凑（标题 `0.94rem`、胶囊 `0.75rem`），支持深浅双模式与移动端自适应换行。

## 4. 布局、间距与页面节奏

- **顶部导航栏**：固定顶部（`fixed_to_top: true`），保持 5 个以内一级核心入口（`Bio`、`Papers`、`Research`、`Experience`、`Notes`）+ 搜索 + 主题切换，带半透明磨砂底边细线；移动端对长 Brand 文本启用安全截断避免挤压右侧图标。
- **区块垂直间距**：
  - 首页（`content/_index.md`）：`6rem`，拉开 Hero、Publications 与 Talks 之间的呼吸感。
  - 履历页（`content/experience.md`）：`5rem`，教育经历置顶（`is_education_first: true`），技能与爱好简洁分栏。
  - 专题长文页（`notes.md`、`research.md`）：`2rem`，以连贯阅读体验为主，隐藏干扰性的分享按钮与上下篇翻页（`share: false`、`pager: false`），底部保留克制的 Giscus 讨论区。

## 5. 科研内容专属组件规范（公式、插图、视频）

1. **数学公式（LaTeX）**：
   - 行内公式与行间公式均需保证在移动端支持安全换行或独立横向滚动，不得撑破页面宽度。
2. **科研插图与 *Nature* 风格精密科学示意图**：
   - 保持居中、清晰图注与合适圆角/留白；
   - `Research` 页定制科学插画严格遵循 ***Nature* / *Nature Energy* / *Nature Physics*** 期刊 *News & Views* 精密制图审美（纯白 `#FFFFFF` 净底、锐利几何、真实金属/石英玻璃光学质感与克制科学色盘，不使用手绘水彩纸纹或粗糙草图，且图内零文字防乱码），外层采用 `.research-art-frame` 纯白画框容器适配深浅双模式；
   - 白底实验流程/机理图继续使用 `.research-canvas` 浅色衬底，避免深色模式下生硬反差或线条不可见。
3. **实验视频（OH*、Mie scattering 等）**：
   - 燃烧高速成像视频多为竖屏/窄画幅（如 `256×458`、`256×364`、`960×1280`），容器必须采用 `width: fit-content` + `max-height: 440px`（`width: auto; max-width: 100%`），避免竖屏视频被拉宽至整栏宽度导致严重纵向占屏或拉伸模糊；
   - 默认不自动播放带声内容，提供清晰控制条（`controls="yes"`）与简洁物理工况说明文字。
4. **可爱且有物理内涵的轻量微动画（Research Page）**：
   - 保持零重型前端框架依赖（纯原生 SVG + `layouts/partials/hooks/body-end/interactive.html`），完整适配 Light/Dark 配色变量、`prefers-reduced-motion` 与移动端缩放；
   - 通过灵动亲切的视觉表达（如微混喷嘴气泡与眨眼跳动氢火焰 `#flame-toy`、点击可触发声波涟漪的 V 型火焰面 `#vflame-toy`）把抽象的燃烧声学机理变得有趣易懂，同时页面正文保持极简留白。
5. **PDF 与外部学术链接**：
   - 论文、海报、笔记 PDF 统一存放在 `static/uploads/`，使用规范命名与清晰按钮标签，确保无死链。

## 6. 样式定制与代码维护原则

- **优先配置驱动**：能通过 `config/_default/params.yaml` 与页面 frontmatter `design` 完成的调整，不引入额外 CSS。
- **轻量增量覆写**：精细样式统一收敛在 `assets/css/custom.css`（Hugo Blox `blox-tailwind v0.3.1` 原生按需加载并自动压缩指纹化），采用明确语义类（如 `.note-list`、`.note-pill`、`.research-figure`、`.research-canvas`、`.research-media`、`.research-equation`），不整套复制上游主题模板。
- **无多余依赖**：不引入沉重前端框架或冗余第三方脚本，保持静态页面轻快加载。

## 7. 桌面端与移动端浏览器验收清单

每次涉及页面结构、样式或内容排版变更时，须在浏览器中同时检查：

- **桌面端**（参考 `1440×900`）与 **移动端**（参考 `390×844`）
- **浅色模式** 与 **深色模式**
- **核查要点**：
  - [ ] 导航栏不遮挡锚点内容、移动端折叠菜单交互正常、无文字挤压换行异常。
  - [ ] 首屏 Hero 图像、头像与文字对比度清晰，移动端堆叠顺序自然。
  - [ ] 零横向滚动溢出（重点检查长论文标题、行间数学公式、代码与实验视频）。
  - [ ] 图片、视频、PDF 链接与站内跳转全部正常加载，无 404 或控制台报错。
  - [ ] 排版层级、留白节奏与细节质感一致，无 AI 模板化堆砌感。
