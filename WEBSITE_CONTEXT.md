# Website Context

本文档用于长期维护个人学术网站的项目记忆，帮助每次开发任务快速对齐技术栈、目录结构、真实内容、部署链路与已知问题。

## 1. 站点定位与真实信息

- **站点名称**：`W. Liang's Homepage` / `Weiyuan Liang | Thermoacoustic and flow physics`
- **线上主地址**：https://weiyuanliang.netlify.app/
- **站长身份**：Weiyuan Liang，香港理工大学（The Hong Kong Polytechnic University, PolyU）博士生。
- **教育背景**：
  - M.Eng. Mechanics，南方科技大学（Southern University of Science and Technology, SUSTech，2023–2026）
  - B.Eng.，华中科技大学（Huazhong University of Science and Technology, HUST，2018–2022）
- **核心研究方向**：
  - Combustion Instability（Thermoacoustic Instability）
  - Fluid Mechanics
  - Acoustics（内流声学产生与传播）
  - 聚焦清洁燃烧与替代燃料（尤其是纯氢微混燃烧、非刚性燃料喷射、火焰传递函数 FTF、当量比脉动、光学诊断与 G-equation 理论/数值研究）
- **公开学术主页**：GitHub、Google Scholar、ResearchGate、ORCID（维护于 `content/authors/admin/_index.md`）。
- **隐私边界**：本仓库为**公开 GitHub 仓库**。邮箱、微信等在 `content/authors/admin/_index.md` 中留空或已注释的私人联系方式不得擅自恢复公开；文档与配置中不得写入凭据、令牌或本机绝对路径。

## 2. 技术栈与核心依赖（严禁擅自更换）

| 类别 | 当前方案 | 配置位置 |
| --- | --- | --- |
| 静态站点生成器 | Hugo Extended `0.136.5` | `hugoblox.yaml`、`netlify.toml` |
| 主题与模块化框架 | Hugo Blox Builder (`blox-tailwind v0.3.1` + `blox-plugin-netlify`) | `go.mod`、`config/_default/module.yaml` |
| 站内搜索 | Pagefind（构建后对 `public` 生成索引） | `netlify.toml` |
| 评论系统 | Giscus（绑定本仓库 GitHub Discussions） | `config/_default/params.yaml` |
| 访问分析 | Microsoft Clarity | `config/_default/params.yaml` |
| 主站语言 | 英文（`en-us`） | `config/_default/hugo.yaml`、`config/_default/languages.yaml` |

## 3. Git 分支与部署链路

- **正式发布分支**：`New`（默认提交并推送至 `origin/New`）。
- **主要托管与部署平台**：**Netlify**（由 `netlify.toml` 驱动）。
  - 生产构建命令：`hugo --gc --minify -b $URL && npx pagefind --source 'public'`
  - 发布目录：`public`
  - 关键环境变量：`HUGO_VERSION = "0.136.5"`、`HUGO_ENABLEGITINFO = "true"`
  - 缓存插件：`netlify-plugin-hugo-cache-resources`
- **远程仓库说明**：
  - 本地配置了 `origin` 与 `superman` 两个 remote，均指向 `https://github.com/taco-bro/academic-website.git`；常规发布统一推送至 `origin` 的 `New` 分支。
- **历史分支与备用工作流**：
  - 仓库保留了 `main` 分支以及 `.github/workflows/publish.yaml`（GitHub Pages）、`.github/workflows/import-publications.yml`（BibTeX 自动导入 PR，均监听 `main`）。当前线上站点以 `New` 分支 + Netlify 为准，切勿未经确认将更改合并或推送到 `main`。
- **提交规范**：严格使用 Conventional Commits（如 `feat:`、`fix:`、`style:`、`content:`、`docs:`、`chore:`），禁止强制推送、改写提交历史或覆盖未提交修改。

## 4. 项目目录与页面结构

### 配置层 (`config/_default/`)
- `hugo.yaml`：站点标题、`baseURL`、语言、分页、RSS/HTML 输出、图片压缩参数（Lanczos, quality 90）。
- `params.yaml`：外观（`mode: system`、`color: emerald`）、固定顶部导航栏、CC 协议页脚、日期格式、数学公式、隐私与评论/统计配置。
- `menus.yaml`：顶部主导航，当前启用 5 项（`Research` 已暂时注释隐藏）：
  1. `Bio` (`/`)
  2. `Papers` (`/#papers`)
  3. `Journey` (`journey/`，双轨纵向滚动研究与生活树)
  4. `Experience` (`experience/`)
  5. `Notes` (`notes/`)
- `module.yaml`：Hugo Modules 导入与自定义挂载点（`layouts/`、`assets/`、`hugo-blox/blox/`）。

### 内容层 (`content/`)
- `_index.md`：首页（`type: landing`），保持精简个人主页结构（不设课题组式 News 栏目），由 3 个区块组成：
  1. `resume-biography-3`（暗色背景图 `assets/media/background.jpg` + `admin` 原版个人简介）
  2. `Publications`（`collection`，`view: citation`，Jon Barron 风格左侧缩略图/编辑部铭牌 + 右侧标题/作者/期刊/1 句话 TL;DR + 内联 Abstract & BibTeX 抽屉，来源 `content/publication/`）
  3. `Talks & Presentations`（`collection`，`view: citation`，同上视觉缩略图与内联交互样式，来源 `content/presentations/`）
- `authors/admin/_index.md`：个人简介、头衔、机构、社交链接、研究兴趣、教育经历、技能、爱好与 `avatar.jpg`。
- `experience.md`：履历页（`resume-experience` 教育经历优先 + `resume-skills` 隐藏百分比）。
- `notes.md`：单列精简版科研与课程笔记清单（不细分多层分类，保持单屏高扫读效率，采用 `.note-list`、轻量化等宽主题标签 `.note-topic` 与胶囊标签直链 `static/uploads/` PDF 及代码仓库，开启评论）。
- `research.md`：（**当前已通过 `draft: true` 与 `menus.yaml` 注释暂时隐藏，素材与代码均完整保留**）精简个人风格研究可视化导览，配有 3 张 ***Nature* 期刊精密科学制图风格**的定制插画（`static/uploads/Images/research-hero-thermoacoustics.jpg`、`research-rayleigh-loop.jpg`、`research-laser-diagnostics.jpg`）、两枚轻量可爱的原生 SVG 物理微动画（`#flame-toy`、`#vflame-toy`）、图文并排的实验视频展示（`.research-split`）以及学术机理图与 KaTeX 公式。
- `publication/`：期刊论文与工作论文（目前 3 篇：*Energy* 2026、*Proceedings of the Combustion Institute* 2026、Working Paper；已统一纯 DOI、补充 `venue_badge`/`tldr` 与 `cite.bib`）。
- `presentations/`：会议报告与学术海报（目前 3 篇：ASPACC 2025、TP 2025 Summer School Poster、41st International Symposium on Combustion WIPP 2026；均配有视觉缩略图、`venue_badge`/`tldr` 及 `cite.bib`）。
- `project_EQR/`、`project_hydrogen/`、`myNotes/BurgersEq/`：细分项目与笔记目录（修改前需核对站内引用）。
- `event/`、`post/`：空占位目录（已配置 `build: { render: never, list: never }` 不输出页面；原主题示例 `event/example/`、`teaching/`、`myNotes/data-visualization/` 已清理）。

### 静态资源与自定义扩展
- `assets/css/custom.css`：轻量自定义样式层（由 `blox-tailwind v0.3.1` 自动压缩并指纹化加载），负责编辑部字体栈、导航细节、Hero 渐变遮罩、News 时间线、Jon Barron 风格论文缩略图/内联抽屉、Notes 列表、Distill 风格 Research 元数据/交互式物理图解与科研画布/视频容器。
- `assets/media/`：Hero 背景图 `background.jpg`、研究演示视频（`.mp4`）、自定义图标（`icons/custom/`）。
- `static/uploads/`：对外分发的论文 PDF、会议摘要、海报 PDF、课程/理论推导笔记 PDF 及研究插图（`Images/`）。
- `layouts/partials/views/citation.html`：覆写 `blox-tailwind` 默认 `citation` 视图，实现 Jon Barron 风格左侧视觉缩略图/编辑部铭牌 + 右侧高信息密度文献块 + 内联 `Abstract` / `BibTeX` 折叠抽屉。
- `layouts/partials/hooks/head-end/typography.html`：按需加载 `Newsreader` 衬线标题字体与 `JetBrains Mono` 等宽字体。
- `layouts/partials/hooks/body-end/interactive.html`：纯原生轻量脚本，驱动内联 Abstract/BibTeX 展开复制与 Research 页交互式声学-当量比模态转换图解（零重型依赖）。
- `layouts/partials/hooks/head-end/github-button.html`：自定义 `<head>` 尾部脚本钩子。
- `.gitignore`：忽略 `public/`、`resources/_gen/`、`.hugo_build.lock`、`.vscode/` 等本地产物。

## 5. 本地构建与验收环境备忘

- **本地构建前提**：需安装 **Hugo Extended `0.136.5`** 与 **Go**（解析 Hugo Modules），并具备 **Node.js / npx**（运行 Pagefind）。当前开发机已装 `node`、`npx`、`gh`，`hugo` 与 `go` 尚未配置到 `PATH`。
- **浏览器实测前提**：使用浏览器自动化检查桌面端与移动端时，需确保本机 Chrome 已运行并开启远程调试（访问 `chrome://inspect/#remote-debugging` 启用）。

## 6. 后续可迭代事项（Backlog）

1. **个人资料按需补充**：`content/authors/admin/_index.md` 中 PolyU PhD 教育经历已补充基础条目，后续可按需补全入学日期、导师/课题组与简介；准备好公开简历 PDF 后可在 `content/_index.md` 启用 `Download CV` 按钮。
2. **Research 页面预留素材**：`content/research.md` 中注释保留的 200 Hz / 1.4 kHz 微混实验视频、`Mie_Scattering.mp4`、`Quasi_Period_Oscillations.png` 与当量比脉动专题待后续按需上线。
3. **本地构建工具链**：如需本地即时预览，可安装 Hugo Extended `0.136.5` 与 Go；线上自动化构建由 Netlify 接管并可通过 Netlify 插件直接查询部署状态。

## 7. 变更记录

- **2026-12-24（启用临时维护页暂停公开访问）**：新增独立无外部依赖的 `static/maintenance.html` 并在 `netlify.toml` 中通过 `[[redirects]]`（`/* -> /maintenance.html`, `status = 503`, `force = true`）启用全站临时维护模式；所有站点内容与页面完整保留，恢复开放只需注释或删除 `netlify.toml` 末尾的两个 `[[redirects]]` 区块即可。
- **2026-12-24（新增 Journey 双轨纵向滚动研究与生活树）**：新增 `content/journey.md` 并在主导航启用 `Journey`（`Bio / Papers / Journey / Experience / Notes`）；采用“左支翡翠绿科研 Highlight + 右支暖琥珀生活切片”的双轨纵向树布局，中轴随页面滚动实时向下生长，支持 `All / Research / Life` 一键筛选（单轨模式下自动居中收束为单轴树）与移动端单列自适应，完整适配深浅双模式与 `prefers-reduced-motion`。
- **2026-12-24（全站视觉精修与细节打磨）**：基于线上桌面/移动端与深浅双模式实测结果完成新一轮排版与细节精修：修复移动端导航栏两行折行并统一深浅模式顶栏背景与链接对比度；消除首页 `Publications` / `Talks & Presentations` 标题下方过大空白与年份逗号前多余空格；为无缩略图论文铭牌（`.jb-thumb-plate`）补齐声波线条装饰样式，柔化深色模式下白底科研插图反差并修复 ASPACC 2025 缩略图裁切，统一按钮大小写风格；将 `Experience` 页统一为 `Newsreader` 编辑部衬线标题、居中 `780px` 阅读宽度并修复 `Technical Skills` 与 `Hobbies` 双栏顶部对齐；优化 `Notes` 页主题标签左对齐双列网格、精简 Dowling (1999) 重复引用、修复移动端窗口缩放侧栏溢出，并在 `interactive.html` 中新增 Giscus 评论区深浅色实时同步；最后收束全站页脚细线与视觉层级。
- **2026-12-24（恢复原版 About Me 并暂时隐藏 Research 页）**：将 `content/authors/admin/_index.md` 的 `About Me` 完整还原为原始文案；通过 `config/_default/menus.yaml` 注释导航项与 `content/research.md` 设置 `draft: true` 暂时隐藏 Research 页面（源码与插画资产保留，后续随时可重新上线）。
- **2026-12-24（Research 插画重绘为 Nature 精密科学风格）**：按站长审美偏好，将 `Research` 页全部 3 张定制插画由水彩手绘重绘为 ***Nature* / *Nature Energy* / *Nature Photonics*** 精密科学 3D 剖视与光学实验制图风格（纯白 `#FFFFFF` 净底、金属/石英玻璃物理质感、零文字防乱码），并同步更新画框背景与图注。
- **2026-12-24（Research 页 Nano Banana 定制科研水彩插画升级）**：使用 Nano Banana 绘制 3 张风格统一的手绘墨线水彩科研插画（顶部热声燃烧管主视觉、热声反馈循环图、532 nm 激光片光 Mie 散射诊断光路图），并升级 `content/research.md` 排版：顶部全宽插画与衬线导语、自激振荡区采用“反馈循环插画 + 竖屏 OH* 实验视频”双栏并排（`.research-split`），与原有两枚可爱物理微动画和学术机理图形成完整个人视觉叙事。
- **2026-12-24（去课题组化 + 可爱物理微动画）**：移除首页 `News` 区块与论文标题旁机构风徽章，将自我介绍切换为自然第一人称口吻，强化个人主页辨识度；大幅精简 `content/research.md`（去除三栏元数据表、小节目录条与多余参数徽章），新增两枚轻量可爱的原生 SVG 物理微动画——会呼吸眨眼的微混氢火焰喷嘴动画（`#flame-toy`，联动空气/燃料气泡与当量比波形）和可点击发射声波涟漪的 V 型火焰面动画（`#vflame-toy`）。
- **2026-12-24（Jon Barron × Distill 风格全面升级）**：引入 `Newsreader` + `Inter var` + `JetBrains Mono` 编辑部字体体系；覆写 `layouts/partials/views/citation.html` 实现 Jon Barron 风格视觉缩略图/编辑部铭牌、1 句话 TL;DR、期刊徽章与内联可折叠 `Abstract` / 一键复制 `BibTeX` 抽屉；首页新增紧凑 `News` 动态时间线；将 `content/research.md` 升级为 Distill 风格技术专文（含元数据头栏、小节跳转目录、工况参数条、关联论文胶囊与纯原生 SVG/JS 交互式声学-当量比模态转换图解 `#eqr-explorer`）；补全 `cite.bib`、Summer School 海报日期、Experience 技能细节与 Notes 轻量主题标签。
- **2026-12-23（排版微调）**：将 `content/notes.md` 精简为扁平单列表（去除过细分组与冗余描述）；在 `assets/css/custom.css` 中覆写 `blox-tailwind` 默认偏大的 `lg:prose-xl` 单页字号体系，收紧 Research 与 Notes 的标题、正文与头部留白比例。
- **2026-12-23（Wave 1 优化）**：修复 `params.yaml` 中 `math`/`privacy_pack` 拼写与 SEO 配置、修复 PolyU 重复协议链接与论文 DOI 重复前缀、补全 GitHub 链接与 PolyU PhD 教育条目、修正英文元数据笔误与 `Master_thesis` 站内断链；全面重构 `notes.md` 与 `research.md` 排版并启用 `{{< math >}}`；新增 `assets/css/custom.css` 自定义样式层；优化导航顺序（`Bio / Papers / Research / Experience / Notes`）；清理 Hugo Blox 模板示例目录并新增 `.gitignore`。
- **2026-12-23**：初始化 `WEBSITE_CONTEXT.md`、`DESIGN_SYSTEM.md` 与工作区持久化规则 `GEMINI.md`，确认正式发布分支为 `New`、主部署平台为 Netlify。
