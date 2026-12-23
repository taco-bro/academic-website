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
- **公开学术主页**：Google Scholar、ResearchGate、ORCID（维护于 `content/authors/admin/_index.md`）。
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
  3. `Experience` (`experience/`)
  4. `Notes` (`notes/`)
  5. `Research` (`research/`)
- `module.yaml`：Hugo Modules 导入与自定义挂载点（`layouts/`、`assets/`、`hugo-blox/blox/`）。

### 内容层 (`content/`)
- `_index.md`：首页（`type: landing`），由 3 个区块组成：
  1. `resume-biography-3`（暗色背景图 `assets/media/background.jpg` + `admin` 个人资料）
  2. `Publications`（`collection`，`view: citation`，来源 `content/publication/`）
  3. `Talks and Conference Presentations`（`collection`，`view: citation`，来源 `content/presentations/`）
- `authors/admin/_index.md`：个人简介、头衔、机构、社交链接、研究兴趣、教育经历、技能、爱好与 `avatar.jpg`。
- `experience.md`：履历页（`resume-experience` 教育经历优先 + `resume-skills` 隐藏百分比）。
- `notes.md`：学习与研究笔记列表（直链 `static/uploads/` 下 PDF 与外部 GitHub 仓库，开启评论）。
- `research.md`：研究方向长文介绍，包含机制配图、LaTeX 公式与 `{{< video >}}` 实验视频（开启评论）。
- `publication/`：期刊论文与工作论文（目前 3 篇：*Energy* 2026、*Proceedings of the Combustion Institute* 2026、Working Paper）。
- `presentations/`：会议报告与学术海报（目前 3 篇：ASPACC 2025、TP 2025 Summer School Poster、41st International Symposium on Combustion WIPP 2026）。
- `project_EQR/`、`project_hydrogen/`、`myNotes/`：细分项目与笔记目录（部分内容为草稿或独立页，修改前需核对站内引用）。
- `event/`、`post/`、`teaching/`：主题模板保留/备用目录，目前未在主导航展示。

### 静态资源与自定义扩展
- `assets/media/`：Hero 背景图 `background.jpg`、研究演示视频（`.mp4`）、自定义图标（`icons/custom/`）。
- `static/uploads/`：对外分发的论文 PDF、会议摘要、海报 PDF、课程/理论推导笔记 PDF 及研究插图（`Images/`）。
- `layouts/partials/hooks/head-end/github-button.html`：自定义 `<head>` 尾部脚本钩子。

## 5. 本地构建与验收环境备忘

- **本地构建前提**：需安装 **Hugo Extended `0.136.5`** 与 **Go**（解析 Hugo Modules），并具备 **Node.js / npx**（运行 Pagefind）。当前开发机已装 `node`、`npx`、`gh`，`hugo` 与 `go` 尚未配置到 `PATH`。
- **浏览器实测前提**：使用浏览器自动化检查桌面端与移动端时，需确保本机 Chrome 已运行并开启远程调试（访问 `chrome://inspect/#remote-debugging` 启用）。

## 6. 巡检发现的已知问题（待后续按需修复）

以下问题在初始化梳理时发现，暂未擅自改动，后续迭代可优先处理：

1. **配置拼写错误**：`config/_default/params.yaml` 中 `features.math.enable` 与 `features.privacy_pack.enable` 均误写为 `ture`（应为 `true`），可能影响公式渲染与隐私配置生效。
2. **个人机构链接错误**：`content/authors/admin/_index.md` 中 PolyU 的 URL 写为 `https://https://www.polyu.edu.hk/`（重复协议前缀）。
3. **HTML 注释嵌套残留**：`content/research.md` 存在嵌套注释 `<!-- ... <!-- ... --> -->`，可能导致页面渲染出多余的 `-->` 字符；且流程图图片的 alt 文本误沿用了 `Quasi_Period_Oscillations`。
4. **过时标签破坏深浅色适配**：`content/notes.md` 与 `content/research.md` 使用 `<font size=3>`、`<font color=blue>` 等旧式标签，建议后续替换为标准 Markdown 与语义化样式。
5. **学术元数据小瑕疵**：`content/publication/Z_Zhao_CnF_WorkingPaper/index.md` 中 `publication` 误拼为 `"In preperation"`；`content/publication/Zhao_PCI2026/index.md` 中期刊名写为 `*Proceeding of Combustion Institute*`；`content/project_hydrogen/Master_thesis/index.md` 中部分站内链接仍指向旧目录名。
6. **缺少 `.gitignore`**：仓库根目录尚无 `.gitignore`，需注意避免误提交 `.vscode/`、`public/`、`resources/_gen/` 等本地产物。

## 7. 变更记录

- **2026-12-23**：初始化 `WEBSITE_CONTEXT.md`、`DESIGN_SYSTEM.md` 与工作区持久化规则 `GEMINI.md`，确认正式发布分支为 `New`、主部署平台为 Netlify。
