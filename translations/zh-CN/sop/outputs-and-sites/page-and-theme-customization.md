---
title: 页面与主题定制
description: 面向站点作者——如何替换首页区块、添加 Logo 或聊天组件、发布自定义页面、修改站点颜色，以及浅色和深色模式的行为。
translation:
  locale: zh-CN
  artifact_ref: 2ff9d5b0-528c-4222-beac-85e3ea3cda8c
  source_digest: 98089ecce132b2828c9e97e21af3607a776ba882b8b667d4950cf130495e5d34
  translated_at: 2026-12-15T11:56:37.347Z
---

# 页面与主题定制

<!-- context:section id="goal" -->
Context 站点零前端代码即可开箱使用，同时也支持站点作者按需深度定制：替换首页区块、添加品牌 Logo、全站悬浮聊天组件、发布纯网站自定义页面，以及调整浅色/深色配色。全部定制文件都留在工作区内（`src/site/` 放 Vue/CSS/Markdown，`src/site/theme.json` 放配色），随常规构建自动生效——绝不手改已批准知识或 `dist/`。

你可以直接编写这些文件，也可以让 Agent 代劳：

> 在顶栏加上我们的 Logo，并添加一个从侧边栏链接过去的支持页面。

```mermaid
flowchart LR
  ext["src/site/<br/>组件、页面、CSS"] --> build["构建"]
  theme["src/site/theme.json"] --> build
  cfg["知识包声明中的<br/>站点扩展"] --> build
  build --> site["网站"]
```
<!-- /context:section -->

<!-- context:section id="extensions" -->
## 声明扩展

```ts
site: {
  title: "Engineering handbook",
  extensions: {
    root: "src/site",
    slots: {
      banner: "components/Banner.vue",
      floating: "components/Chat.vue",
    },
    pages: { support: "pages/support.md" },
  },
}
```

所有路径均相对于 `root`，目录内可放 Vue 组件、CSS、Markdown 和静态资源（目录内用相对导入，外部 npm 依赖声明在工作区 `package.json` 中）。

> **严格的复制与安全规则：** 隐藏文件、`node_modules` 与 `dist` 会被排除（不复制）；**符号链接会被拒绝并导致构建失败**。严禁在前端文件中写入凭据或私有配置。全部站点选项见[Project API](../../product/reference/context/project-api.md)。
<!-- /context:section -->

<!-- context:section id="slots" -->
## 首页与全局插槽

| 插槽 | 默认内容 | 定制方式 |
| --- | --- | --- |
| `banner` | 首页首屏与操作区 | 替换为 Vue 组件 |
| `knowledge` | 知识地图卡片网格 | 替换为 Vue 组件 |
| `resources` | 资源卡片网格 | 替换为 Vue 组件 |
| `footer` | 首页页脚 | 替换为 Vue 组件 |
| `floating` | 空 | 仅客户端渲染，固定在所有页面右下角 |
| `brand` | 站点标题文字 | 顶栏起始位置组件（如品牌 Logo） |

省略插槽即保留默认实现，设为 `false` 则隐藏。组件仅替换自身插槽，绝不覆盖全局导航、语言切换或文章出处信息；内部可导入作用域 CSS 并调用 VitePress `useData()` / `useRoute()`。

**避免首屏语言闪烁：** 为每种语言分别渲染并用 `data-context-locales="<tag>"` 标记，站点样式表会在首绘时隐藏非当前语言；组件挂载后读取 `useData().lang`（[多语言站点](multilingual-sites.md)）。
<!-- /context:section -->

<!-- context:section id="floating" -->
## 添加悬浮聊天或 Bot 组件

`floating` 组件全权负责按钮、面板和展开/收起交互：

- 保证面板不超出视口、保留键盘焦点和关闭按钮，仅在用户点开时按需加载较重的聊天 SDK；
- 站点是纯静态产物（无聊天后端或密钥存储），请对接你自己的已授权后端，并确保服务故障绝不影响正常阅读文档；
- 非悬浮组件必须支持静态渲染（浏览器 API 请包在 `onMounted` 内）。
<!-- /context:section -->

<!-- context:section id="pages" -->
## 仅限网站的自定义页面

每个 `pages` 键会编译为站点 URL 前缀下的 `/custom/<key>.html`，采用受信任 Markdown 并可直接导入 Vue 组件：

```md
# Support

<script setup>
import SupportPanel from '../components/SupportPanel.vue'
</script>

<SupportPanel />
```

**加入站点导航：** 让 Agent 在知识地图中添加一条目标为 `artifact_ref: "site:<key>"`（如 `site:support`）的普通条目即可。知识地图始终通过 `context task adjust` 变更——绝不手改 `src/knowledge-map.yaml` 或其 revision，也不要另起平行 `site.nav` 菜单。未挂导航的自定义页面仍可通过 URL 直接访问，多个菜单项也可指向同一自定义页面。

**与正式知识的边界：** 自定义页面仅供展示（支持页、简介、工具入口），**绝不进入知识包或 LLM Docs**。正式知识应写入已批准页面——其他团队发布的知识包或 Wiki 应作为[按版本发布的来源](../registering-sources/versioned-external-content.md)登记，正式页面修改请走[修订](../review-and-revision/revising-a-page.md)。

**链接与锚点校验：** 构建会检查自定义页面中的全部内部链接与锚点，缺失目标时构建失败并完整列出。标题 ID 统一转小写、将空格与 `.` / `_` 等标点转为 `-`，以数字开头时加前缀 `_`（例如 `3V架构` → `_3v架构`）。
<!-- /context:section -->

<!-- context:section id="theme" -->
## 配色与浅色 / 深色模式

首次构建网站若缺少 `src/site/theme.json`，会自动创建一份默认浅色/深色十六进制配色文件（后续构建绝不覆盖你的配置，删除文件即可恢复默认）。`light` 与 `dark` 均支持 `brand`、`accent`、`background`、`surface`、`text`、`mutedText`、`border`（缺省键继承默认）。

需要时可在 `src/index.ts` 按知识包覆盖：

```ts
kbPackage({ site: { theme: {
  light: { brand: "#6750a4" }, dark: { brand: "#d0bcff" },
} } })
```

- **生效优先级：** 内置默认 → `src/site/theme.json` → 知识包 `site.theme`。
- 离线[审核报告](../review-and-revision/reading-review-reports.md)与 Mermaid 图表自动复用同一套配色。
- 自定义组件请读取 CSS 变量（`--context-brand`、`--context-accent`、`--context-background`、`--context-surface`、`--context-text`、`--context-muted-text`、`--context-border`），避免硬编码颜色。
- 无论系统偏好如何，站点默认以**浅色模式**打开；读者切换后会在同源下全局记忆（同一域名下所有 Context 站点共享），并在首绘前生效避免闪烁。
<!-- /context:section -->

<!-- context:section id="check" -->
## 发布前检查清单

主题与页面定制无需新增来源、运行 Indexer 或重新审核，改完直接重建即可（构建失败保留旧产物）。部署网站文件夹前，建议在**桌面端 + 移动端**、**非根路径前缀**、**深色模式**和**键盘导航**下逐一预览。站点基础选项与部署见[文档站](documentation-sites.md)。
<!-- /context:section -->
