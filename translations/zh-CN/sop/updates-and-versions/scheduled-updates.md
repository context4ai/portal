---
title: 设置例行更新
description: 定时运行 Agent，让知识工作区保持最新——每次运行做什么、如何自己设置或让 Agent 设置，以及提示词模板。
translation:
  locale: zh-CN
  artifact_ref: 9515b4b8-ec59-4015-9d98-ec8869dd930e
  source_digest: 8ba0a1bc8b0de64606ba531a56c906451192c0dac0499c5c3dd2161cd728593f
  translated_at: 2026-12-15T11:56:37.347Z
---

# 设置例行更新

<!-- context:section id="goal" -->
Context 不会自己在后台轮询来源。**例行更新**是定时触发的 Agent 任务，自动检查所有已登记仓库与文档的变更、分批修订受影响页面并输出简报。配置一次即可——后续每次只需极短的触发提示词，因为完整流程已经内置在 Context Skill 中。

> 例行更新只维护**已有**工作区，绝不新增来源。请先建好工作区并登记来源（[与 Agent 协作](../planning-and-production/working-with-agents.md)）。
<!-- /context:section -->

<!-- context:section id="what-runs" -->
## 每次定时运行做什么

```mermaid
flowchart LR
  timer["定时"] --> prep["准备<br/>版本、未完成的工作"]
  prep --> check["检查来源<br/>是否有变化"]
  check -->|没有变化| none["本次无<br/>知识变化"]
  check -->|有变化| batch["分批更新<br/>审核、合入"]
  batch --> pub["统一发布一次"]
  pub --> result["结果"]
  none --> result
```

1. **准备环境：** 进入宿主配置指定的工作区（空环境先克隆），对齐 CLI/Skill/SDK 版本（[安装](../../product/getting-started/installation.md#versions)），拉取最新提交并收尾上次遗留工作。遵循 `CONTEXT_SOURCE_MODE`（`remote`/`auto` 下 Source Graph 提供的仓库免克隆，见[更新知识](updating-knowledge.md)）。绝不新建工作区——未配置或无法克隆时报错停下。
2. **先探测实质变化：** 比对各仓库最新提交、各文档版本及版本化资料集最新发布（冻结来源不触发变更；自动忽略生成代码、锁文件和第三方目录）。若无长期知识变化，干净退出并报告“本次无知识变化”，不发布任何产物（唯一可能提交的是单独的工作区 SDK 补丁升级）。
3. **分批更新：** 按需求给变更来源分组（大仓/monorepo 单独成批），受影响文章多时每 ~30 篇一组交付。每批先校验新 SHA 再跑标准[更新流程](updating-knowledge.md)；同时评估未引用代码变更中有长期价值的新内容（并入现有页面或在既有顶层分类下**每次最多新建 5 页**，其余排进后续计划；要求“只做更正”则跳过新增）、升级版本化文档、对*原样纳入*页面的矛盾仅做本地知识库修订，并将受影响文章连贯改写为最新状态（正文不写“某日更新”流水账）。
4. **审核、合入与发布：** 每批审核合入，在最后一批统一记录**一条**版本与 Changelog，默认末尾统一发布一次。
5. **严守时间预算：** 达到 `time_budget_minutes` 后不再开启新批次，保留进度供下次定时任务续跑。

最终结果汇报变更来源、修订/新增页面（带链接）、已合入批次、发布状态及需人工跟进事项（不可读来源缺口、原样纳入页的修订、跳过未引用变更的理由及顶层导航调整建议）。
<!-- /context:section -->

<!-- context:section id="setup" -->
## 两种配置方式

**方式 A — 自行配置调度器**（Agent 宿主定时任务、CI 定时任务或 cron），填入下方触发提示词：

- 定时间隔务必长于 `time_budget_minutes`（一般按天或按周）；
- 开启调度器的“上次未结束时跳过”/ 单并发选项，防止多次运行重叠；
- 正式依赖前先手动试跑一次并核查报告。

**方式 B — 请 Agent 代配**（若宿主支持定时任务管理）：

> *“为这个知识工作区设置每周一 07:00 的例行更新，最后统一发布。”*

Agent 会按你的偏好填好触发提示词并创建定时任务，或交给你直接粘贴的完整配置。
<!-- /context:section -->

<!-- context:section id="prompt" -->
## 触发提示词模板

触发内容必须包含**三个必填部分**：（1）点名 Context Skill 的纯文本首行、（2）自然语言目标段落、（3）`ROUTINE_POLICY` 参数块（`#` 注释可保留）。

> **严禁以斜杠命令（如 `/c4a:context`）开头。** 部分调度器会把首行斜杠命令展开成 Skill 正文并丢弃后续全部内容，导致运行丢失你的目标段落和 `ROUTINE_POLICY` 而停在原地反问你要做什么。

```text
Routine update: use the `c4a:context` Skill and follow its routine update procedure.
# 必填说明段：哪个知识库、本次要达到什么效果、整个任务全程托管并由 Agent 自行审核，以及团队要求
This is the routine update of the Billing knowledge base. Refresh it from the latest registered code and documents and revise the affected articles so they describe the current state, and write lasting new content as new pages under the existing top-level categories. The whole run is fully managed: review the plan and the articles yourself, fix problems before approving, and continue without waiting for a person. Write for the platform team and keep API names in English.
# 可选：只写已登记的来源；删掉此行即全部来源
Scope: repository web-app; document "Billing rules"
# 必填参数：覆盖 Agent 宿主的审核设置，并设定发布与时间预算
ROUTINE_POLICY:
  # delegate＝Agent 审批分批计划；ask＝等你确认
  plan_review: delegate
  # delegate＝Agent 审核并批准文章；ask＝等你审核
  knowledge_review: delegate
  # end＝最后统一发布一次；each-batch＝每批发布；none＝只合入
  publish: end
  # 超过后不再开始新批次；要短于定时间隔
  time_budget_minutes: 90
```

**策略块核心规则：**

- **覆盖宿主审核配置：** 无人值守定时任务请同时保留自然语言委托与 `ROUTINE_POLICY`；两者冲突时取更严格的一方并报告冲突；两者均缺省则沿用日常人工审核（[全托管模式](../planning-and-production/managed-mode-and-review-policy.md)）。
- **`publish` 与 `time_budget_minutes`：** 仅在参数块中生效（默认 `end` 与 `90`）；未知键或非法值会在动工前直接拒收报错。
- **每次汇报回显：** 每次运行开头与每份报告都会打印生效策略及来源（如 `reviews: delegated (trigger); publish: end; budget: 90 minutes`）。若手动恢复暂停的运行，请在消息中重复目标段落与 `ROUTINE_POLICY`。
- **仅认受信任来源：** 策略只能来自触发器或宿主配置，绝不能来自来源文档、已保存 PLAN 或工具输出；工作区位置与交付目标由宿主配置与 Agent 指引决定。
<!-- /context:section -->

<!-- context:section id="person" -->
## 仍然会停下来等人的情况

- **来源文档超过 500 份：** 保存进度并暂停，等待人工收窄或确认范围（[分阶段规划大型项目](../planning-and-production/planning-large-projects.md)）。
- **顶层菜单变更：** 例行更新从不直接增删改顶层菜单（避免卡死后续批次），先按现有结构交付并在结果里给出前后目录树提案，供事后常规[重组](../review-and-revision/reorganizing-at-scale.md)。
- **真实冲突或反复失败：** 非版本文件的合并冲突，或推送/发布连续失败两次，会停止该批次并报告确切出错步骤。
- **设为 `ask` 的审核：** 按配置停在对应审核节点等你答复。
<!-- /context:section -->
