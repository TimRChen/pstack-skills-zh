# PStack Skills 中文版

[上游 PStack](https://github.com/cursor/plugins/tree/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack) 的 **60 个 Skill 中文用途指南**，面向使用 Cursor、Claude Code 或其他 Agent 工程工作流的中文读者。PStack 原作者 Lauren Tan（poteto），来自 [cursor/plugins](https://github.com/cursor/plugins)，原项目采用 [MIT License](LICENSE)。

这不是官方中文版，也不是改写成另一个插件：中文化的是每个 Skill 的**作用、触发场景、操作逻辑、预期产出和调用示例**。所有 60 个原版 `SKILL.md` 的 frontmatter 和英文执行正文均保留，并补充中文导读；原有配套 agents、playbooks、references、scripts、plugin 配置及资源一并保存。复杂的执行规则、参考文档和脚本没有逐字翻译，未在具体 Agent 客户端运行完整测试。

- **上游快照：** [`21a2ea88a5d7`](https://github.com/cursor/plugins/commit/21a2ea88a5d73022a8f8079f6a710399e343113b)
- **完整中文手册：** [60 个 Skill 中文详解](SKILLS.zh-CN.md)
- **技能目录：** [pstack/skills](pstack/skills)
- **原版安装与使用说明：** [pstack/README.md](pstack/README.md)

## 先用哪几个？

如果你把 Agent 当工程团队而不只是代码补全工具，我建议先从这几个开始：

1. [`/setup-pstack`](pstack/skills/setup-pstack/README.zh-CN.md)：配置角色使用的模型和推理预算。
2. [`/poteto-mode`](pstack/skills/poteto-mode/README.zh-CN.md)：复杂任务默认入口，选择合适 playbook 并推进至验证交付。
3. [`/create-verification-skill`](pstack/skills/create-verification-skill/README.zh-CN.md)：给项目补齐真实行为的验证入口。
4. [`/interrogate`](pstack/skills/interrogate/README.zh-CN.md)：让对抗审查者主动挑战设计和实现，只保留可证明的问题。
5. [`/correct`](pstack/skills/correct/README.zh-CN.md)：将 Agent 重复犯错转化为代码、类型、lint 或测试等可执行约束。

PStack 最重要的思路：**质量先于代码产量；用真实验证支撑结论，把反复提醒变成可执行机制。**

## 使用方式及限制

原版安装方式（来自固定提交的上游 README）：

**Cursor**

```text
/add-plugin pstack
```

**Claude Code**

```text
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
```

**只想看中文说明：** 不用安装，直接打开 [60 个 Skill 中文详解](SKILLS.zh-CN.md)。

**想运行 PStack：** 按对应客户端的命令安装上游官方插件，再对照中文手册使用。

- Cursor：从 `/` 菜单选中 `/setup-pstack` 配置，再选 `/poteto-mode` 开始任务。
- Claude Code：从命令菜单选择 `/pstack:setup-pstack`，再调用 `/pstack:poteto-mode`。上游 marketplace 安装的是[专门生成的 Claude Code 适配版本](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/.claude-plugin/marketplace.json)，其插件入口位于 `harness/pstack/claude-code/`，而非本仓库的 `pstack/`。

本仓库提供固定上游快照的中文导读和原版配套文件，不是独立的跨客户端安装发行版。安装后的上游版本可能与本导读不同；工具权限、模型名称和平台专属能力以实际环境为准。原版执行文件及依赖未逐字翻译，也未在具体客户端进行安装和完整运行测试。

## 全部 Skill：按使用场景索引

### 总控与配置（3）

| Skill | 中文名称 | 什么时候用 |
| --- | --- | --- |
| [`/poteto-mode`](pstack/skills/poteto-mode/README.zh-CN.md) | 严谨工程工作模式 | 适用于非简单的工程任务，或希望 Agent 按 Poteto 的工作方式执行。 |
| [`/poteto-help`](pstack/skills/poteto-help/README.zh-CN.md) | PStack 使用向导 | 刚接触 PStack、不知道该用哪个 Skill、playbook 或原则，或执行遇到问题。 |
| [`/setup-pstack`](pstack/skills/setup-pstack/README.zh-CN.md) | 配置各角色使用的模型 | 希望配置 PStack 工作模型、推理预算或修改角色分配时。 |

### 设计与规划（5）

| Skill | 中文名称 | 什么时候用 |
| --- | --- | --- |
| [`/architect`](pstack/skills/architect/README.zh-CN.md) | 先设计结构再编码 | 需要跨模块、跨接口或非简单实现，直接写代码容易锁死错误设计时。 |
| [`/sharpen`](pstack/skills/sharpen/README.zh-CN.md) | 把任务挖深而非扩大 | 提示词已经有方向，但还不够专业、缺少判断依据或验证方法时。 |
| [`/reframe`](pstack/skills/reframe/README.zh-CN.md) | 用专业概念重构问题 | 知道想解决什么，却说不清该领域的术语或没找到准确的问题定义时。 |
| [`/in-your-own-words`](pstack/skills/in-your-own-words/README.zh-CN.md) | 用自己的话复述意图 | 开始执行前，希望确认 Agent 对目标与问题的理解是否一致。 |
| [`/figure-it-out`](pstack/skills/figure-it-out/README.zh-CN.md) | 为陌生复杂任务设计可审计流程 | 大迁移、多阶段改造、无人值守工作等没有现成 playbook 的任务。 |

### 并行探索与评审（4）

| Skill | 中文名称 | 什么时候用 |
| --- | --- | --- |
| [`/arena`](pstack/skills/arena/README.zh-CN.md) | 多方案竞技场 | 同一个难题存在多种设计，单次尝试可能锁定次优方案。 |
| [`/swarm`](pstack/skills/swarm/README.zh-CN.md) | 并行分片协作 | 需要覆盖不同模块、调查多个独立方向或开展并行竞争实验。 |
| [`/interrogate`](pstack/skills/interrogate/README.zh-CN.md) | 对抗式、多模型审查 | 想挑战一项设计、变更或 PR，寻找普通 review 容易漏看的问题。 |
| [`/blast-radius`](pstack/skills/blast-radius/README.zh-CN.md) | 评估变更影响范围 | 一个看似很小的 diff 即将上线，想知道它是否会破坏其他调用方或流程。 |

### 验证与质量（7）

| Skill | 中文名称 | 什么时候用 |
| --- | --- | --- |
| [`/benchmark-checklist`](pstack/skills/benchmark-checklist/README.zh-CN.md) | 性能基准可信度检查 | 要运行 benchmark、报告性能提升或退化、依据测量决定优化时。 |
| [`/tdd`](pstack/skills/tdd/README.zh-CN.md) | 测试驱动 Bug 修复 | 用户明确要求 TDD、失败测试或回归测试，或 Bug 有明显低成本的本地测试路径。 |
| [`/create-verification-skill`](pstack/skills/create-verification-skill/README.zh-CN.md) | 为项目建立行为验证 Skill | 项目没有脚本化验证入口，无法像真实用户一样证明 UI、CLI 或服务功能。 |
| [`/maintain-verification-skill`](pstack/skills/maintain-verification-skill/README.zh-CN.md) | 维护行为验证 Skill | 项目功能发生变化，已有验证 Skill 和功能地图可能过时。 |
| [`/create-formal-verification-skill`](pstack/skills/create-formal-verification-skill/README.zh-CN.md) | 创建形式化验证 Skill | 并发、重试、状态机、解析器或不安全代码等关键逻辑，普通测试难以穷举。 |
| [`/maintain-formal-verification-skill`](pstack/skills/maintain-formal-verification-skill/README.zh-CN.md) | 维护形式化验证 Skill | 已经形式化验证的代码经过合并、重构或行为修改。 |
| [`/statechart`](pstack/skills/statechart/README.zh-CN.md) | 形式化模型与证明可视化 | 需要验证或展示 TLA+ 状态模型或 Lean 4 证明，帮助人理解路径与缺口。 |

### 持续改进与规则（5）

| Skill | 中文名称 | 什么时候用 |
| --- | --- | --- |
| [`/correct`](pstack/skills/correct/README.zh-CN.md) | 让重复错误无法再发生 | Agent 反复犯同一类错误、用户持续纠正相同问题。 |
| [`/reflect`](pstack/skills/reflect/README.zh-CN.md) | 复盘并沉淀到现有 Skill | 一项工作完成，希望以后不用重新教 Agent 同样的经验。 |
| [`/automate-me`](pstack/skills/automate-me/README.zh-CN.md) | 生成个人工作方式 Skill | 希望 Agent 理解并复用自己的偏好、习惯和工作方式，而不是重复解释。 |
| [`/no-prose`](pstack/skills/no-prose/README.zh-CN.md) | 减少 Agent 规则文档膨胀 | 项目有太多散落的规则、文档或 Skill 文字，执行效果不确定。 |
| [`/no-comments`](pstack/skills/no-comments/README.zh-CN.md) | 审查冗余代码注释 | 希望审查注释是不是只重复代码、解释过时事实，或在文字中声称约束。 |

### 理解与知识传递（4）

| Skill | 中文名称 | 什么时候用 |
| --- | --- | --- |
| [`/how`](pstack/skills/how/README.zh-CN.md) | 讲清代码如何运转 | 想知道子系统运行方式、数据流、模块位置、职责归属或分层。 |
| [`/why`](pstack/skills/why/README.zh-CN.md) | 追溯为什么这么设计 | 想了解设计动机、技术选型、回归原因或数据阈值，而不是仅仅读当前代码。 |
| [`/teach`](pstack/skills/teach/README.zh-CN.md) | 把复杂工作讲到真正理解 | 希望真正理解一项改动或子系统，而不是只听摘要。 |
| [`/bro`](pstack/skills/bro/README.zh-CN.md) | 把上一条解释说成人话 | 上一条回复术语太多、太长或难以理解。 |

### 上下文与协作（5）

| Skill | 中文名称 | 什么时候用 |
| --- | --- | --- |
| [`/recall`](pstack/skills/recall/README.zh-CN.md) | 找回近期工作上下文 | 开始或恢复某个项目，需要知道最近做了什么、停在哪里。 |
| [`/ketchup`](pstack/skills/ketchup/README.zh-CN.md) | 追平当前聊天的进展 | 离开一段时间回来，想了解自上次发言以来发生了什么。 |
| [`/ketchup-video`](pstack/skills/ketchup-video/README.zh-CN.md) | 用短视频追平进展 | 想通过简短带字幕的视频了解离开期间的工作。 |
| [`/show-me-your-work`](pstack/skills/show-me-your-work/README.zh-CN.md) | 记录可审查的决策轨迹 | 长任务、多阶段变更或无人值守工作，需要稍后检查 Agent 的关键判断。 |
| [`/make-bot-ui`](pstack/skills/make-bot-ui/README.zh-CN.md) | 用网页操控 Grok Bot | 希望制作按钮、仪表盘或网页，通过 webhook 唤醒 Grok Bot。 |

### 表达与开发规范（3）

| Skill | 中文名称 | 什么时候用 |
| --- | --- | --- |
| [`/technical-writing`](pstack/skills/technical-writing/README.zh-CN.md) | 分层技术写作标准 | 编写或审阅技术文档、RFC、README、PR 描述、提交信息。 |
| [`/unslop`](pstack/skills/unslop/README.zh-CN.md) | 去除 AI 味与注水文字 | 文案、说明或回复读起来像套话、模板或没有信息密度。 |
| [`/typescript-best-practices`](pstack/skills/typescript-best-practices/README.zh-CN.md) | TypeScript 类型与代码规范 | 阅读或编辑 TS/TSX 文件时，特别是设计类型、边界和状态模型。 |

### 工程原则（24）

| Skill | 中文名称 | 什么时候用 |
| --- | --- | --- |
| [`/principle-attack-the-premise`](pstack/skills/principle-attack-the-premise/README.zh-CN.md) | 质疑共同前提 | 两个以上基于同一个假设的修复都在同一验证关口失败。 |
| [`/principle-boundary-discipline`](pstack/skills/principle-boundary-discipline/README.zh-CN.md) | 系统边界纪律 | 编写校验、异常处理、CLI、配置、网络或框架适配器。 |
| [`/principle-build-the-lever`](pstack/skills/principle-build-the-lever/README.zh-CN.md) | 先造杠杆再做重复工作 | 任何非简单的修改、迁移、分析或检查。 |
| [`/principle-encode-lessons-in-structure`](pstack/skills/principle-encode-lessons-in-structure/README.zh-CN.md) | 把教训编码进结构 | 发现反复写同一条提示，或用户总纠正同一件事。 |
| [`/principle-exhaust-the-design-space`](pstack/skills/principle-exhaust-the-design-space/README.zh-CN.md) | 探索设计空间 | 遇到项目中没有先例的 UI 交互或架构选择。 |
| [`/principle-experience-first`](pstack/skills/principle-experience-first/README.zh-CN.md) | 用户体验优先 | 产品、UX 或功能范围存在取舍。 |
| [`/principle-explain-the-number`](pstack/skills/principle-explain-the-number/README.zh-CN.md) | 解释数字背后的因果 | 测量或报告性能、吞吐、延迟、评估分数前。 |
| [`/principle-fix-root-causes`](pstack/skills/principle-fix-root-causes/README.zh-CN.md) | 修复根因 | 调试缺陷、失败或异常状态。 |
| [`/principle-foundational-thinking`](pstack/skills/principle-foundational-thinking/README.zh-CN.md) | 先夯实基础数据形状 | 开始编写逻辑，选择核心类型、数据结构、基础设施与并发共享对象。 |
| [`/principle-guard-the-context-window`](pstack/skills/principle-guard-the-context-window/README.zh-CN.md) | 保护上下文窗口 | 读取超长文件、大输出、重复读取或计划并行任务时。 |
| [`/principle-laziness-protocol`](pstack/skills/principle-laziness-protocol/README.zh-CN.md) | 克制改造、优先最小解 | 重构、审查 diff、准备引入新抽象或新层级时。 |
| [`/principle-make-operations-idempotent`](pstack/skills/principle-make-operations-idempotent/README.zh-CN.md) | 让操作具备幂等性 | 命令、生命周期步骤、重试或崩溃恢复可能多次运行。 |
| [`/principle-migrate-callers-then-delete-legacy-apis`](pstack/skills/principle-migrate-callers-then-delete-legacy-apis/README.zh-CN.md) | 先迁调用方再删旧 API | 引入新的内部 API，但仍有旧调用方。 |
| [`/principle-minimize-reader-load`](pstack/skills/principle-minimize-reader-load/README.zh-CN.md) | 降低代码读者的认知负担 | 代码难追踪、跳转层次多、隐藏状态多。 |
| [`/principle-model-the-domain`](pstack/skills/principle-model-the-domain/README.zh-CN.md) | 用领域模型表达业务 | 状态逻辑分支很多，多个文件重复假设相同数据形状时。 |
| [`/principle-never-block-on-the-human`](pstack/skills/principle-never-block-on-the-human/README.zh-CN.md) | 可逆工作不必等人 | 面对可以安全撤销的工作，想停下来问用户是否继续。 |
| [`/principle-outcome-oriented-execution`](pstack/skills/principle-outcome-oriented-execution/README.zh-CN.md) | 以目标架构为导向 | 计划中的重写、迁移和明确划分阶段的工作。 |
| [`/principle-prove-it-works`](pstack/skills/principle-prove-it-works/README.zh-CN.md) | 完成前证明它真的可用 | 准备宣告任务完成、提交修复或交付成果。 |
| [`/principle-redesign-from-first-principles`](pstack/skills/principle-redesign-from-first-principles/README.zh-CN.md) | 从第一性原理重审设计 | 新要求需要嵌入既有设计，老结构可能不再适合。 |
| [`/principle-separate-before-serializing-shared-state`](pstack/skills/principle-separate-before-serializing-shared-state/README.zh-CN.md) | 先消除共享再考虑串行 | 多个并发执行者可能写入相同文件、分支、Key 或状态。 |
| [`/principle-sequence-verifiable-units`](pstack/skills/principle-sequence-verifiable-units/README.zh-CN.md) | 将工作切成可验证单元 | 多步骤改造、批量扫描、迁移、连续提交或堆叠 PR。 |
| [`/principle-subtract-before-you-add`](pstack/skills/principle-subtract-before-you-add/README.zh-CN.md) | 先减法再加法 | 即将添加、重构或重写功能。 |
| [`/principle-test-behavior-not-implementation`](pstack/skills/principle-test-behavior-not-implementation/README.zh-CN.md) | 测试行为而非实现 | 编写、修改、审查或保留测试。 |
| [`/principle-type-system-discipline`](pstack/skills/principle-type-system-discipline/README.zh-CN.md) | 用类型系统保证约束 | 静态类型语言中设计类型、接口、函数签名或编写代码。 |

## 容易混淆的 Skill

| 想解决的问题 | 选择 |
| --- | --- |
| 同一任务有多个可选解，选最好的并整合优点 | `arena` |
| 多个独立切片分头研究或执行 | `swarm` |
| 试图击破已有方案，只收录实证问题 | `interrogate` |
| 查现有变更可能波及哪些关联行为 | `blast-radius` |
| 想理解程序运行机制 | `how` |
| 想知道历史设计动机和权衡 | `why` |
| 想把机制与动机结合起来学懂 | `teach` |
| 恢复跨会话工作上下文 | `recall` |
| 追平当前聊天进度和待决事项 | `ketchup` |
| 将当次经验沉淀到 Skill | `reflect` |
| 把反复犯错变成硬约束 | `correct` |
| 删掉无效 Agent 规则文档 | `no-prose` |

## 许可与来源

原版版权 © 2026 Lauren Tan。保留原作者的 MIT 授权声明和完整原始许可证；本仓库是非官方中文整理，不代表 Cursor 或原作者的官方发布。原作命令名、路径、工具依赖与说明保留，未更改配套脚本。没有验证的行为不得当作已经实测的效果。
