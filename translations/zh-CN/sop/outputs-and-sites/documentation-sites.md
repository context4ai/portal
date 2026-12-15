---
title: 文档站
description: 如何为知识包添加文档网站、读者能得到什么（含内置 LLM Docs）、导航和首页卡片如何设置，以及如何预览和部署站点。
translation:
  locale: zh-CN
  artifact_ref: e4aba8fd-3086-4983-a371-5bded4db7520
  source_digest: a1ce07b6cca1b77ea2e811c2bd489bfd3b50af893928b50218cf9acffc77b7b8
  translated_at: 2026-12-15T11:56:37.347Z
---

# 文档站

<!-- context:section id="goal" -->
Context **文档站**是一个零后端静态网站，与你的知识包基于同一批已批准知识编译生成。开启后，每次构建会同时输出知识包和同级网站文件夹（自带内置 LLM Docs），可直接本地预览或上传至任意静态托管服务。

```mermaid
flowchart LR
  map["知识地图"] --> build["构建"]
  approved["已批准的知识"] --> build
  ext["站点定制<br/>（可选）"] --> build
  build --> site["网站文件夹<br/>（自带内置 llms.txt）"]
  site --> preview["本地预览"]
  site --> host["你的静态托管"]
```
<!-- /context:section -->

<!-- context:section id="enable" -->
## 告诉 Agent 你想要什么

| 你的需求 | Agent 的做法 |
| --- | --- |
| **知识包 + 网站** | 由同一份知识包声明同时构建两者 |
| **只要知识包** | 关闭网站、重建并删除旧的网站文件夹 |
| **之后补加网站** | 开启网站、将尚未编排的页面放入导航后重建 |
| **只为分享而要网站** | 同样构建知识包，但仅分享网站文件夹 |

示例请求：

> 添加一个标题为“Project knowledge”的英文文档站，托管在 `/docs/` 下，并在首页放一个指向我们仓库的链接。

Agent 会在 `src/index.ts` 中配置标题、语言、URL 前缀和首页卡片。URL 前缀只改链接不改输出目录名——目录名取知识包名去掉末尾一个 `-kb`（如 `project-kb` 产出 `dist/project-kb/` 与 `dist/project-site/`）。完整选项见[Project API](../../product/reference/context/project-api.md)。
<!-- /context:section -->

<!-- context:section id="features" -->
## 站点内置特性

![文章页脚来源关系图示意](../../assets/guides/site-source-map.png)

- **首页与分区导航：** 知识地图顶层分区自动成为顶栏菜单与首页卡片；左侧边栏只展示当前分区页面，分区落地页将子分组呈现为卡片。
- **本地离线搜索：** 点击搜索按钮或按 `Cmd/Ctrl+K` 即刻检索，无需任何外部搜索服务。
- **浅色与深色主题：** 默认以浅色打开，切换后自动跨页记忆（[页面与主题定制](page-and-theme-customization.md)）。
- **友好 404 页面：** 访问不存在路径时按读者语言显示 404 并提供回首页链接。
- **交互式 Mermaid 图表：** 浏览器内原生渲染，支持自适应、100%、缩放、全屏与源码查看（无效图表展示源码与提示，不阻断发布）。
- **行内出处与页脚来源关系图（Source Map）：** 默认开启（`site.sourceMap: false` 可退回纯列表）。每篇文章底部自动生成交互式**来源关系图**——中间是本文各小节，四周按来源类型分组列出被引用的文档与代码；悬停高亮关联、点击直达固定提交行号，窄屏自动切为列表视图，并在下方联动展示引用相同来源的相关文章。正文行内代码提到被引用仓库的文件或目录时也会直链对应固定版本。
- **内置 LLM Docs 与 Changelog：** 同一次构建自动产出的纯文本[LLM Docs](#llm-docs)与工作区 Changelog 直接从站点链出。

代码示例与原始 HTML 始终安全展示，绝不执行。
<!-- /context:section -->

<!-- context:section id="navigation" -->
## 导航完全由知识地图驱动

`src/knowledge-map.yaml` 控制侧边栏。每条记录以稳定身份指向页面——改标签名或换分组**永不改变页面 URL**，同一页也可多处挂接并共享唯一 URL。构建前所有选中页面都须在知识地图中落位（尚在规划中的分组允许暂时为空）。

**每一层严格按你指定的顺序展示：** 文章与子目录可任意交错排列（如先放概览与快速上手，再接指南和参考目录）。分区落地页同步保持该顺序，将目录渲为卡片、将连续的散落文章合并进同一张共享卡片。*(注：`0.7.82` 之前的版本总会把目录排在同级文章之前。)* 调序方法见[大规模重组](../review-and-revision/reorganizing-at-scale.md)。

**额外链接与隐藏分组：**

- 可请 Agent 添加顶栏外链、**更多**菜单项（如放在地图之外的发布说明）、图标链接或自定义站点标题跳转地址（`/` 开头指向同源路径，方便在 `/docs/` 下与同域应用联动）。详见[Project API](../../product/reference/context/project-api.md)。
- 希望某些仅供 Agent 阅读的材料不出现在网站菜单、但保留在知识包与 LLM Docs 中？放进知识地图的**隐藏分组**即可（从站点入口页链过去，或再从网站包中排除路径以彻底不在网站呈现；见[知识包](knowledge-packages.md)）。
<!-- /context:section -->

<!-- context:section id="home-cards" -->
## 首页资源卡片

资源卡片用于把读者引向站点之外的入口（如维护知识库的代码仓库），支持外链、一键复制命令或两者兼备；精选卡片还会同时出现在首页顶部操作区。

卡片内容全部来自真实依据（你确认过的配置、工作区 Git 远端或真实部署结果），绝不编造链接或留空占位。更新卡片需重新构建并重新部署。
<!-- /context:section -->

<!-- context:section id="llm-docs" -->
## 内置 LLM Docs（以及独立文本包）

每次构建文档站都会在网站文件夹内自动生成纯文本 **LLM Docs**（遵循站点 URL 前缀），供模型上下文、检索管线或读者直接消费原始已批准 Markdown：

| 文件 | 内容 |
| --- | --- |
| `llms.txt` | 保留知识地图分组、顺序与多处挂接的索引 |
| `llms-full.txt` | 所有选中已批准页面按首次出现顺序拼接的完整全文 |
| `llms/pages/<identity>.txt` | 每篇已批准页面对应的单页原始 Markdown |
| `llms/index.html` | 站点上的落地页，提供索引、全文链接与知识地图浏览 |

即使站点开启多语言，LLM Docs 也始终保持工作区主语言。文本文件附带 UTF-8 BOM 以防托管环境省略 charset 时乱码（推荐以 `text/plain; charset=utf-8` 返回）。任何页面或知识地图变更都会同步重建站点与 LLM Docs，构建失败时保留旧产物。

**不需要网站，只要纯文本？** 可在[开工报告](../planning-and-production/start-reports.md)或之后随时要求构建**独立 LLM 文本包**（*“也为这份知识构建一个 LLM 文本包。”*）。它会在 `dist/` 下按同一知识地图产出 `llms.txt`（使用独立模板）、`llms-full.txt` 和单页文本文件，并可与[知识包](knowledge-packages.md)并存。声明方式见[Project API](../../product/reference/context/project-api.md)。
<!-- /context:section -->

<!-- context:section id="build" -->
## 本地预览

用自然语言直接告诉 Agent：

> 构建站点并打开本地预览。

Agent 会先在暂存目录完成生成（失败不毁旧产物），再起本地 HTTP 服务提供预览。完成汇报分别列出**知识包**、**网站**与**LLM 文本**的状态（`generated` / `failed` / `not selected`）、导航覆盖率及已验证的本地预览 URL。

构建同时会校验自定义页面内的所有内部链接与标题锚点，只要缺少目标就会报错并逐一列出（[页面与主题定制](page-and-theme-customization.md)）。构建无需重读源代码仓库，没有本地检出也能打包与部署；但部署前 Agent 仍会核查引用来源是否发生移动、变更或缺失。
<!-- /context:section -->

<!-- context:section id="deploy" -->
## 部署到静态托管

用你自己的静态托管工具部署**网站文件夹里的内容**即可（Context 本身不包含托管服务、登录或自动部署）。每次构建成功后 Agent 会指出待部署目录；若你已授权目标平台，也会调用兼容的部署 Skill，并在实测线上 URL 可达后才报告成功。**切勿部署** `sources/`、私有工作区状态或整个知识包目录。

站点上线后，让 Agent 将公开地址记入知识包，查询 Skill 即可把回答直接链向线上文档页（该地址作为访问提示持久化，跨重建保留）。

延伸阅读：[页面与主题定制](page-and-theme-customization.md) · [多语言站点](multilingual-sites.md)。
<!-- /context:section -->
