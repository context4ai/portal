---
title: 定制输出模板
description: 如何在首次构建前接受或调整知识包模板（入口页、查询 Skill 和目录导航），以及每次构建对模板强制执行的规则。
translation:
  locale: zh-CN
  artifact_ref: 145efe1c-4969-48ef-8514-1e016773a775
  source_digest: e55968c94940225647330f0d0213ab84653a13ac24163cd00932f3dbacf9c224
  translated_at: 2026-12-15T11:56:37.347Z
---

# 定制输出模板

<!-- context:section id="goal" -->
每个知识包都由工作区中的**知识包模板**渲染生成（默认 `src/package-templates/kb/`），由模板提供入口页、查询 Skill 和 Agent 说明，再由构建注入选中的已批准页面。默认生成的模板开箱即用；只有需要注入业务术语、精选入口导航、路由提示或专用任务 Skill 时再定制：

> 把查询 Skill 重命名为 `android-query`，并让入口页按模块分组。

```mermaid
flowchart LR
  tpl["src/package-templates/kb/"] --> render["用 Handlebars 渲染"]
  vars["内置变量和自定义变量"] --> render
  render --> out["dist/name/"]
  approved["选中的已批准页面"] --> out
  out --> check["路径、链接和<br/>如实性检查"]
```
<!-- /context:section -->

<!-- context:section id="review" -->
## 首次构建前先接受或定制

第一次构建之前，Agent 会请你选择**原样接受默认模板**或**调整 `src/package-templates/` 下的文件**（自己改或让 Agent 改）。Context 会记录你确认过的模板文件，但不评判模板文案。
<!-- /context:section -->

<!-- context:section id="layout" -->
## 模板结构与必选文件

```text
src/package-templates/
├── kb/
│   ├── AGENTS.md
│   ├── wikis/
│   │   └── index.md
│   ├── others/
│   │   └── context/
│   │       └── search-guide.md
│   └── skills/
│       └── context-knowledge-query/
│           ├── SKILL.md
│           └── scripts/
│               └── search.mjs
└── llms/
    └── llms.txt
```

**硬性结构规则：**

- 至少包含一个 `SKILL.md` 与 `wikis/index.md`（仅有 `AGENTS.md` 会被拒）。
- 每个渲染后的 Skill 位于 `skills/<skill-name>/SKILL.md` 且 frontmatter 中的 `name` 与目录名一致（Context 绝不从包名自动推导 Skill 名）。
- 仅在需要超出常规知识检索的能力时才新增额外 Skill。
<!-- /context:section -->

<!-- context:section id="entry" -->
## 入口页与目录索引

`wikis/index.md` 是知识包大门——写清覆盖范围、目标读者与查询方式。每个启用的根目录（`wikis/`、`guides/`、`rules/`、`feats/`）都会生成索引。默认情况下，小子目录折叠进最近的上级索引，只有当某目录会向父级暴露 **> 50 条目** 时才生成独立 `index.md`（阈值可配置）。

在 `wikis/index.md` 中借助 Handlebars 内置变量编排自定义导航：

```handlebars
{{#each knowledgeGroups}}
## {{title}} ({{count}})
{{#each items}}
- [{{title}}]({{href}})
{{/each}}
{{/each}}
```

| 变量 | 提供内容 |
| --- | --- |
| `{{displayName}}`、`{{packageName}}` | 知识包显示名与包名 |
| `{{knowledgeCount}}`、`{{knowledgeTimestamp}}` | 选中页面总数与最新时间戳 |
| `{{knowledgeItems}}` | 选中页面扁平元数据列表 |
| `{{knowledgeGroups}}` | 按根目录与一级子目录分组的页面 |
| `{{knowledgeTreeNodes}}`、`{{knowledgeTree}}` | 嵌套目录树或 Markdown 树预览 |
| `{{wikisRoot}}` … `{{featsRoot}}` | 相对包根路径，便于 Skill 内链接 |

完整辅助函数、条件判断与自定义传参见[模板变量](../../product/reference/context/template-variables.md)。
<!-- /context:section -->

<!-- context:section id="skill" -->
## 不破坏共享查询 Skill 的前提下调优检索

默认的 `context-knowledge-query` Skill 由 **Context 统一托管**且跨所有知识包一致（装一份即可服务全部知识包），因此 `context build` 会自动覆盖旧版或手改过的副本，直接改它不会保留。

正确做法是把全部包专属调优写进 **`others/context/search-guide.md`**（业务术语表、同义词、高频问题、每类任务的首选入口页），Skill 在检索前会优先阅读它。若确需独立查询逻辑，请在另一目录以不同 `name` 并列添加新 Skill。

> **从旧版 `skills/knowledge-query/` 升级：** 下次构建时 Context 会自动将其替换为同语言的 `context-knowledge-query`、补齐缺失的 `search-guide.md` 并报告替换结果，方便你把旧 Skill 的定制提示迁入 `search-guide.md`。
<!-- /context:section -->

<!-- context:section id="rules" -->
## 每次构建强制校验的四条规则

1. **禁止第二套知识真源：** 模板中描述覆盖范围、边界、缺口或限制的文字必须有已批准知识、包清单或结构数据支撑——事实请写入已批准页面。
2. **禁止路径冲突：** 模板先于页面渲染，不得与任何选中页面或自动生成的索引撞路径（请重命名模板文件或排除对应页面）。
3. **链接必须有效：** 根索引和子索引中的每条相对链接都必须能在包内解析。
4. **永远在源头修复：** 修改模板、已批准页面或 `src/index.ts` 后重建，绝不手补 `dist/`。

自动检查只保结构正确，不替代人工判断内容对读者是否真有用——务必抽查构建产物。完整 API 见[包模板](../../product/reference/context/package-templates.md)。
<!-- /context:section -->
