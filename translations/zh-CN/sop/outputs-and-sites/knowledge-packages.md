---
title: 知识包
description: Context 知识包包含哪些内容，如何选择产出，要告诉 Agent 什么，以及在分发知识包前构建会检查什么。
translation:
  locale: zh-CN
  artifact_ref: dd3c374a-bcf7-4e9c-ba89-e83008198efa
  source_digest: a7320918c156a93362213290403a9161c19bd04630b0ad8f762cfd0cd3bd06fc
  translated_at: 2026-12-15T11:56:37.347Z
---

# 知识包

<!-- context:section id="goal" -->
**知识包**是 Context 工作区面向 Agent 的交付产物：`dist/` 下的一个自包含文件夹，供其他 Agent 安装并查询。它打包了面向读者的已批准页面、通用查询技能（`context-knowledge-query`）以及把每个分发文件映射回工作区来源的构建清单。同一次构建还能同时生成静态文档站与纯文本 LLM Docs。

本小节覆盖页面批准之后的全部产物：知识包（本页）、[文档站与 LLM Docs](documentation-sites.md)、[页面与主题定制](page-and-theme-customization.md)、[多语言站点](multilingual-sites.md)与[定制输出模板](custom-output-templates.md)。

```mermaid
flowchart LR
  approved["已批准的知识"] --> build["构建"]
  tpl["知识包模板"] --> build
  build --> kb["知识包<br/>dist/name/"]
  build --> site["网站（可选）"]
  kb --> agent["安装到<br/>其他 Agent"]
```
<!-- /context:section -->

<!-- context:section id="choose" -->
## 选择产出

在[开工报告](../planning-and-production/start-reports.md)里一次勾选所需产物，后续步骤沿用该选择：

- [x] **Agent 知识包**——每个新工作区的默认产物
- [x] **文档网站**——默认随知识包一起构建（自带内置 LLM Docs）
- [ ] **独立 LLM 文本包**——无需网站时的可选纯文本导出；参见[文档站 — LLM Docs](documentation-sites.md#llm-docs)

你也可以只停在已批准 Markdown、不运行构建。选中产物即授予构建权限。

**随时用自然语言修改产物选择：**

> 为这个知识包加上文档网站，并排除 `internal/` 下的所有内容。

**仅放进知识包、不在站点菜单展示的内容：**

> 把 API 字段表只放进知识包，并从 API 概览页链接过去。

Agent 会把这些页面放入 `src/knowledge-map.yaml` 的**隐藏分组**：它们留在知识包导航与 LLM Docs 中，但从网站菜单隐藏（若从入口页链过去仍可访问；若同时从网站包排除路径则彻底不在网站发布）。你无需手写 `src/index.ts`，全部选项见[Project API](../../product/reference/context/project-api.md)与[包模板](../../product/reference/context/package-templates.md)。
<!-- /context:section -->

<!-- context:section id="contents" -->
## 知识包里有什么

```text
dist/<package-name>/
├── AGENTS.md
├── skills/
│   └── context-knowledge-query/
│       ├── SKILL.md
│       └── scripts/search.mjs
├── others/context/search-guide.md   # 知识包专属检索提示
├── wikis/
│   ├── index.md          # 知识包入口页
│   ├── codeindex/ ...
│   ├── business/ ...
│   └── product/ ...
├── guides/ ...           # architecture、sop、faq、decision、incident
├── rules/ ...            # standards、test
├── feats/ ...
├── others/assets/ ...    # 随包打包的图片与资源
└── context-build-inventory.json
```

由于文件夹本身已带知识包名，内部根目录保持扁平（`wikis/`、`guides/`、`rules/`、`feats/`）。页面按分类路由——如 `sop` 落到 `guides/sop/`，`codeindex` 落到 `wikis/codeindex/`（[知识分类](../../product/reference/context/knowledge-collections.md)）：`wikis/` 承载结构化实体与关系知识，`guides/` 和 `rules/` 负责解释、落地操作或施加约束。

包内页面已做读者化清理：移除内部标记并自动在文末附加可读 **Sources** 章节（仓库链接带固定提交和行号区间，文档链接带采集归属），精确到小节的证据链留在工作区中。
<!-- /context:section -->

<!-- context:section id="rules" -->
## 给 Agent 工具的规则（`rules/`）

`standards` 和 `test` 分类下的页面随 `rules/` 交付。由于部分 AI 工具会把 `rules/` 复制进自身的规则目录并在**每次会话**自动注入，请保持规则精炼且具强约束力；参考性资料（配置字典、枚举表、方法论）应放到 `product`、`architecture` 或改到 `guides/` 下交付。

**体量护栏（默认单文件 16 KB、总计 64 KB）：** 超过上限不会阻断构建，构建汇总会附带规则报告列出超大文件。Agent 会与你一起核对哪些属于真正的约束规则（对每次会话必需的标记 `alwaysApply: true`）、哪些应改到 `guides/` 下，仅在你同意后更新 `src/index.ts` 并重建：

```ts
kbPackage({
  name: "team-kb",
  template: "src/package-templates/kb",
  rules: {
    exclude: ["standards/config-keys.md", "standards/metrics/**"], // shipped under guides/standards/
    alwaysApply: ["standards/red-lines.md"],                     // marked alwaysApply: true
    limits: { fileKb: 16, totalKb: 64 },                          // defaults
  },
})
```

路径支持 `*` 和 `**` 通配符。确需更大规则时可直接调高上限；构建绝不因大小自动移动、丢弃或阻断规则。（比 CLI 旧的工作区 SDK 会忽略 `rules` 并先提示升级 SDK。）详见[Project API](../../product/reference/context/project-api.md)。
<!-- /context:section -->

<!-- context:section id="query" -->
## Agent 如何查询知识包

随包附带的 `context-knowledge-query` Skill 在所有 Context 知识包中完全一致，因此**安装一份即可服务所有可见知识包**（当前包、`--root`/`--base` 目录、`CONTEXT_KNOWLEDGE_PACKAGES` 或宿主包管理器记录的包）。它先读 `others/context/search-guide.md`，再按**结构优先**方式查询：

1. 从每个根目录生成的目录索引出发；
2. 借助 `context-build-inventory.json` 中记录的页面关系定位关联内容；
3. 打开最可能相关的页面并引用可见标题与段落；
4. 包内确实未覆盖时如实报告知识缺口。

索引不足以收敛或单页过大时，内置 `search.mjs` 按相关度对 Markdown 片段排序作为线索（最终仍以页面正文与关系为准）。若正文不足以定论，Skill 会沿 **Sources** 链接回溯（通过授权工具读取固定提交的代码，或打开原文档），绝不宣称读过未打开的来源。
<!-- /context:section -->

<!-- context:section id="build" -->
## 构建与图片打包

构建**仅读取已批准知识**。新生成的知识包模板必须在首次构建前接受或修改（[定制输出模板](custom-output-templates.md)）。

已批准页面引用的图片与资源默认打包进 `others/assets/`：单张图片上限 **≤ 1 MiB**，全部图片合计 **≤ 40 MiB**（超大图片仅在 `dist/` 中压缩为 WebP，绝不改动原始来源或 `knowledge/`）。来源审计文件与采集报告绝不作为读者资源发布。
<!-- /context:section -->

<!-- context:section id="checks" -->
## 构建自动执行的检查

| 检查项 | 强制约束 |
| --- | --- |
| **模板如实** | 模板中声称覆盖面、范围或缺口的文字必须有已批准知识或包结构数据支撑 |
| **索引链接** | 每个自动生成的目录索引都必须能在包内有效解析 |
| **路径冲突** | 模板文件不得与任何选中知识页面落到同一路径 |
| **关系覆盖** | 清单明确记录代码索引页是否含最新关系数据（区分“未发现依赖”与“尚未检查”） |

检查失败时，Agent 会修复模板、已批准知识或包声明后重建，绝不手改 `dist/`。详见[定制输出模板](custom-output-templates.md)。
<!-- /context:section -->

<!-- context:section id="install" -->
## 使用知识包

既可直接在 `dist/` 路径使用，也可复制到 Agent 宿主可读的任意目录。Claude Code、Codex 与 Cursor 接入步骤见[在 Agent 中使用知识包](../querying-knowledge/using-packages-in-agents.md)。
<!-- /context:section -->
