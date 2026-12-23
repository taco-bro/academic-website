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
- `menus.yaml`：顶部主导航，当前启用 5 项：
  1. `Bio` (`/`)
  2. `Papers` (`/#papers`)
  3. `Research` (`research/`)
  4. `Experience` (`experience/`)
  5. `Notes` (`notes/`)
- `module.yaml`：Hugo Modules 导入与自定义挂载点（`layouts/`、`assets/`、`hugo-blox/blox/`）。

### 内容层 (`content/`)
- `_index.md`：首页（`type: landing`），由 3 个区块组成：
  1. `resume-biography-3`（暗色背景图 `assets/media/background.jpg` + `admin` 个人资料）
  2. `Publications`（`collection`，`view: citation`，来源 `content/publication/`）
  3. `Talks and Conference Presentations`（`collection`，`view: citation`，来源 `content/presentations/`）
- `authors/admin/_index.md`：个人简介、头衔、机构、社交链接、研究兴趣、教育经历、技能、爱好与 `avatar.jpg`。
- `experience.md`：履历页（`resume-experience` 教育经历优先 + `resume-skills` 隐藏百分比）。
- `notes.md`：单列精简版科研与课程笔记清单（不细分多层分类，保持单屏高扫读效率，采用 `.note-list` 与胶囊标签直链 `static/uploads/` PDF 及代码仓库，开启评论）。
- `research.md`：研究方向长文介绍，包含带浅色画布容器的学术机理图、KaTeX `{{< math >}}` 数学公式与响应式 `{{< video >}}` 实验视频（开启评论）。
- `publication/`：期刊论文与工作论文（目前 3 篇：*Energy* 2026、*Proceedings of the Combustion Institute* 2026、Working Paper；已统一使用纯 DOI 编号）。
- `presentations/`：会议报告与学术海报（目前 3 篇：ASPACC 2025、TP 2025 Summer School Poster、41st International Symposium on Combustion WIPP 2026）。
- `project_EQR/`、`project_hydrogen/`、`myNotes/BurgersEq/`：细分项目与笔记目录（修改前需核对站内引用）。
- `event/`、`post/`：空占位目录（已配置 `build: { render: never, list: never }` 不输出页面；原主题示例 `event/example/`、`teaching/`、`myNotes/data-visualization/` 已清理）。

### 静态资源与自定义扩展
- `assets/css/custom.css`：轻量自定义样式层（由 `blox-tailwind v0.3.1` 自动压缩并指纹化加载），负责导航细节、移动端 Brand 截断防挤压、Hero 渐变遮罩、论文引用分隔、Notes 列表与 Research 科研画布/视频容器。
- `assets/media/`：Hero 背景图 `background.jpg`、研究演示视频（`.mp4`）、自定义图标（`icons/custom/`）。
- `static/uploads/`：对外分发的论文 PDF、会议摘要、海报 PDF、课程/理论推导笔记 PDF 及研究插图（`Images/`）。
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

- **2026-12-23（排版微调）**：将 `content/notes.md` 精简为扁平单列表（去除过细分组与冗余描述）；在 `assets/css/custom.css` 中覆写 `blox-tailwind` 默认偏大的 `lg:prose-xl` 单页字号体系，收紧 Research 与 Notes 的标题、正文与头部留白比例。
- **2026-12-23（Wave 1 优化）**：修复 `params.yaml` 中 `math`/`privacy_pack` 拼写与 SEO 配置、修复 PolyU 重复协议链接与论文 DOI 重复前缀、补全 GitHub 链接与 PolyU PhD 教育条目、修正英文元数据笔误与 `Master_thesis` 站内断链；全面重构 `notes.md` 与 `research.md` 排版并启用 `{{< math >}}`；新增 `assets/css/custom.css` 自定义样式层；优化导航顺序（`Bio / Papers / Research / Experience / Notes`）；清理 Hugo Blox 模板示例目录并新增 `.gitignore`。
- **2026-12-23**：初始化 `WEBSITE_CONTEXT.md`、`DESIGN_SYSTEM.md` 与工作区持久化规则 `GEMINI.md`，确认正式发布分支为 `New`、主部署平台为 Netlify。
