---
title: 多语言站点
description: 如何用多种读者语言发布 Context 站点，Agent 如何在每一轮中保持翻译最新，以及翻译过期或缺失时读者会看到什么。
translation:
  locale: zh-CN
  artifact_ref: d06659b7-7f4c-4aae-8a9a-0d5a9de20642
  source_digest: f3d5eecf424fc90d915086ef076d81847e3e2913089526339a7aa64165058c7a
  translated_at: 2026-12-15T11:56:37.347Z
---

# 多语言站点

<!-- context:section id="goal" -->
Context 文档站支持在**同一个 URL 下为所有页面提供多语言阅读**。只需声明目标语言，Agent 就会在每一轮里增量翻译已批准页面与导航标题，站点自动为读者呈现偏好语言（缺失译文时优雅回退至主语言原文）。

> **单一真源：** 主语言下的已批准知识始终是唯一真源——翻译只面向站点读者，绝不影响审核、证据核验或 Agent 知识包。

```mermaid
flowchart LR
  approved["已批准的页面<br/>主语言"] --> tr["Agent 翻译<br/>变化的内容"]
  tr --> files["知识工作区中的<br/>翻译"]
  approved --> build["构建"]
  files --> build
  build --> page["一个页面，<br/>所有语言"]
```
<!-- /context:section -->

<!-- context:section id="declare" -->
## 声明读者语言

用自然语言告诉 Agent：

> 为站点添加简体中文版本，标题为 项目知识。

它会在 `site.locales` 中加入对应语言：

```ts
site: {
  lang: "en-US",
  locales: { "zh-CN": { title: "项目知识" } },
}
```

每种语言均可覆盖 `label`、`title`、`description` 和首页配置——只填有差异的字段即可（未填的首页字段先继承主语言，再回退到内置默认，因此仅翻译 `title` 仍保留主语言按钮与资源卡片）。链接、导航与自定义页面无需按语言分路由，因为每个页面都同时打包全部语言。

**语言选择优先级：** 读者已保存的偏好（默认同源站点共享） → 浏览器语言 → 站点主语言。即便未配置额外语言，界面语言按钮仍可在中英文之间切换站点界面。全部选项见[Project API](../../product/reference/context/project-api.md)。
<!-- /context:section -->

<!-- context:section id="workflow" -->
## 翻译在每轮工作流中的位置

配置语言后，翻译会在页面批准之后、版本记录之前自动衔接：

- **首轮：** 翻译全部已批准页面和导航标题。
- **后续轮次：** 从既有译文出发，只增量更新上次翻译以来发生变化的页面和标题（每轮将已批准页面与译文一并提交时体验最佳）。
- **跳过本轮：** 对 Agent 说 *“本轮跳过翻译”*——待翻页面暂以主语言发布，下一轮再提示。

**提交时的严格结构检查：** 译文必须原样保留章节 ID、代码块、命令、文件路径和链接目标，只翻译说明文字、标题和图表标签。跨页链接到特定章节时务必使用**章节 ID**（如 `installation.md#versions`）而非本地化标题锚点；遇到标题锚点链接会提醒 Agent 将原文链接修正为章节 ID。只要批次中有任一译文未通过校验，**整批都不会保存**。底层命令见[CLI 命令](../../product/reference/context/cli-commands.md)。
<!-- /context:section -->

<!-- context:section id="storage" -->
## 译文存放在哪里

译文按语言存放在工作区的 `translations/` 目录下，紧邻翻译后的导航标题。它们是工作区正式资产：纳入 Git 提交、随版本记录，修改任意译文都会触发网站重建。
<!-- /context:section -->

<!-- context:section id="freshness" -->
## 译文时效状态

每份译文都会记录它对应的已批准页面摘要：

| 状态 | 含义 | 站点向读者展示 |
| --- | --- | --- |
| **最新** | 与当前已批准页面一致 | 直接显示译文 |
| **过期** | 翻译后主语言原文已有改动 | 显示译文 + 过期提示条（支持一键切回原文） |
| **缺失** | 尚未翻译 | 显示主语言原文 + 提示 |

未改动标题、描述或正文的变更不会让译文过期。已下线页面的旧译文会在下一次翻译轮次自动清理（即使没有其他页面需翻译），而仅被某知识包排除的页面译文保持不动。构建报告按语言汇总最新、过期与缺失数量。
<!-- /context:section -->

<!-- context:section id="reading" -->
## 读者实际体验

- **统一 URL 与回退：** 未翻译的导航标题依次回退至已翻译的页面标题、原文标题。
- **跨语言搜索与锚点：** 本地搜索覆盖全部语言（打开另一语言的搜索结果会自动切换语言）；页内与跨页标题链接（含浏览器前进/后退）始终保持读者当前语言。
- **主语言产物：** LLM Docs 与 Changelog 始终保持工作区主语言。

相关：[文档站](documentation-sites.md) · [页面与主题定制](page-and-theme-customization.md)。
<!-- /context:section -->
