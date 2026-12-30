# PStack 60 个 Skill 中文详解

固定上游提交：[21a2ea88a5d7](https://github.com/cursor/plugins/commit/21a2ea88a5d73022a8f8079f6a710399e343113b)。本手册解读用途，不替代完整原版执行规范。

## 总控与配置（3）

### [`/poteto-mode`](pstack/skills/poteto-mode/README.zh-CN.md) · 严谨工程工作模式

- **适用场景：** 适用于非简单的工程任务，或希望 Agent 按 Poteto 的工作方式执行。
- **具体作用：** 先判断任务类型并选择 playbook，把步骤纳入待办；按需调用其他 Skill，使用合适的子 Agent 和模型；重视简单代码、真实验证、清晰文字以及拿得出证据的结果。
- **预期产出：** 一个有验证闭环的任务结果，而非泛泛的进度汇报。

```text
/poteto-mode 先复现列表滚动漂移，再定位根因并验证修复。
```

### [`/poteto-help`](pstack/skills/poteto-help/README.zh-CN.md) · PStack 使用向导

- **适用场景：** 刚接触 PStack、不知道该用哪个 Skill、playbook 或原则，或执行遇到问题。
- **具体作用：** 先了解要完成什么，指导安装与配置、如何启用 poteto-mode、选择最适合的工作流；针对失败运行给出修正建议，并提供可以直接输入的提示词。
- **预期产出：** 针对当前任务的操作指南和可复制的调用示例。

```text
/poteto-help 我要让 Agent 夜间自主完成重构，怎么选工作流？
```

### [`/setup-pstack`](pstack/skills/setup-pstack/README.zh-CN.md) · 配置各角色使用的模型

- **适用场景：** 希望配置 PStack 工作模型、推理预算或修改角色分配时。
- **具体作用：** 检测实际可用模型，读取当前配置，给出角色与推理档位映射，确认并验证后写入持续生效的配置规则；可进一步建议创建验证 Skill。
- **预期产出：** 一套与当前工具环境相符的模型配置。

```text
/setup-pstack 把实现与审核使用的模型和推理预算分开配置。
```

## 设计与规划（5）

### [`/architect`](pstack/skills/architect/README.zh-CN.md) · 先设计结构再编码

- **适用场景：** 需要跨模块、跨接口或非简单实现，直接写代码容易锁死错误设计时。
- **具体作用：** 先从调用方用法出发，明确类型、函数签名、数据形状及模块归属；画出结构骨架，确认后持续参与实现，避免先堆逻辑再补架构。
- **预期产出：** 可供实现的类型与接口草图、模块边界。

```text
/architect 设计一个可以暂停、恢复的任务调度模块。
```

### [`/sharpen`](pstack/skills/sharpen/README.zh-CN.md) · 把任务挖深而非扩大

- **适用场景：** 提示词已经有方向，但还不够专业、缺少判断依据或验证方法时。
- **具体作用：** 补充专业人士会检查的原始材料、方法、工具和外部验证；能实验的分歧做小原型，真正的产品和偏好抉择仍由用户决定。只改写提示词，不直接执行原任务。
- **预期产出：** 更加聚焦、有证据标准的提示词。

```text
/sharpen 帮我优化“评估这套 Agent 架构”的提示词。
```

### [`/reframe`](pstack/skills/reframe/README.zh-CN.md) · 用专业概念重构问题

- **适用场景：** 知道想解决什么，却说不清该领域的术语或没找到准确的问题定义时。
- **具体作用：** 从用户表述与项目资料提炼问题，区分可能的解释并选择最可能者；补充有真实项目依据的关键术语，借鉴邻近学科并指出类比边界，最后重写描述。
- **预期产出：** 更准确的专业词汇、参照项目与改写后的需求。

```text
/reframe 我想做一个让多人 Agent 协作、可暂停可恢复的系统，但不知怎么描述。
```

### [`/in-your-own-words`](pstack/skills/in-your-own-words/README.zh-CN.md) · 用自己的话复述意图

- **适用场景：** 开始执行前，希望确认 Agent 对目标与问题的理解是否一致。
- **具体作用：** 不照抄用户措辞，复述目标、要解决的问题和所理解的意图；把明显的不确定点暴露出来，避免解决错问题。
- **预期产出：** 简洁的理解确认。

```text
/in-your-own-words 先说说你认为我要解决的是什么问题。
```

### [`/figure-it-out`](pstack/skills/figure-it-out/README.zh-CN.md) · 为陌生复杂任务设计可审计流程

- **适用场景：** 大迁移、多阶段改造、无人值守工作等没有现成 playbook 的任务。
- **具体作用：** 先明确目标、边界与证据，定制合适的工作流；以假设、实验、结果、决策为循环推进并保存审计记录，最终做端到端验证。严谨程度应匹配任务风险。
- **预期产出：** 可执行且可复查的 playbook、决策记录和结果。

```text
/figure-it-out 把同步数据层迁移到异步实现，逐步验证所有调用方。
```

## 并行探索与评审（4）

### [`/arena`](pstack/skills/arena/README.zh-CN.md) · 多方案竞技场

- **适用场景：** 同一个难题存在多种设计，单次尝试可能锁定次优方案。
- **具体作用：** 先统一目标和验收条件，同一任务并行生成多个候选；交叉评判，选出最可靠的底稿，把其他候选中真正更好的部分合并进去，最后重新验证。
- **预期产出：** 经过比较与整合的最佳候选、选择依据和验证结果。

```text
/arena 分别设计三个设置页方案，比较并整合最佳交互。
```

### [`/swarm`](pstack/skills/swarm/README.zh-CN.md) · 并行分片协作

- **适用场景：** 需要覆盖不同模块、调查多个独立方向或开展并行竞争实验。
- **具体作用：** 明确各 worker 的范围与产出，并行执行；等待并收集各自结果、处理重叠或遗漏，最后由主 Agent 统一归纳。与 arena 的同题多解不同，swarm 可按不同切片分工。
- **预期产出：** 一份去重、整合后的综合报告。

```text
/swarm 并行查找各子系统的错误处理缺口，再汇总。
```

### [`/interrogate`](pstack/skills/interrogate/README.zh-CN.md) · 对抗式、多模型审查

- **适用场景：** 想挑战一项设计、变更或 PR，寻找普通 review 容易漏看的问题。
- **具体作用：** 给多个审查者统一问题与攻击面，让它们独立尝试找反例；主 Agent 复查每个发现，只有被运行证据证明的发现才保留。
- **预期产出：** 经过验证的缺陷、复现方式及影响，不把猜想当事实。

```text
/interrogate 对这次并发状态修改做对抗性评审。
```

### [`/blast-radius`](pstack/skills/blast-radius/README.zh-CN.md) · 评估变更影响范围

- **适用场景：** 一个看似很小的 diff 即将上线，想知道它是否会破坏其他调用方或流程。
- **具体作用：** 追踪真实调用、依赖和行为路径，找可能被打破的不变量；用实际运行证明能支撑安全判断的关键事实，说明不能证明的部分。
- **预期产出：** 影响面、关键风险、可复现的安全证据。

```text
/blast-radius 这个公共接口改动会影响哪些业务调用？
```

## 验证与质量（7）

### [`/benchmark-checklist`](pstack/skills/benchmark-checklist/README.zh-CN.md) · 性能基准可信度检查

- **适用场景：** 要运行 benchmark、报告性能提升或退化、依据测量决定优化时。
- **具体作用：** 先明确真正测了什么、限制因素与配置；检查错误、重复性、样本和工作量、端到端相关性，排除测到空操作或不同工作负载的情况。
- **预期产出：** 带环境、方法、数据、限制说明的可信性能结论。

```text
/benchmark-checklist 核查这次接口延迟下降 40% 是否真实。
```

### [`/tdd`](pstack/skills/tdd/README.zh-CN.md) · 测试驱动 Bug 修复

- **适用场景：** 用户明确要求 TDD、失败测试或回归测试，或 Bug 有明显低成本的本地测试路径。
- **具体作用：** 先写能复现行为缺陷且确实失败的测试，再做最小修复、重跑验证；若测试成本过高或路径不清晰，不机械强推 TDD，应说明替代验证。
- **预期产出：** 失败复现、修复和回归测试证据。

```text
/tdd 先写一个能复现重复提交 Bug 的测试，再修复。
```

### [`/create-verification-skill`](pstack/skills/create-verification-skill/README.zh-CN.md) · 为项目建立行为验证 Skill

- **适用场景：** 项目没有脚本化验证入口，无法像真实用户一样证明 UI、CLI 或服务功能。
- **具体作用：** 优先调研仓库现有命令、框架和功能，而不是反复问用户；为项目生成本地 verify Skill，建立功能地图与真实操作路径，再实际执行证明 Skill 可用。
- **预期产出：** 项目专属验证 Skill、功能地图、运行证据及维护入口。

```text
/create-verification-skill 给项目建立能真实操作主要功能的验证流程。
```

### [`/maintain-verification-skill`](pstack/skills/maintain-verification-skill/README.zh-CN.md) · 维护行为验证 Skill

- **适用场景：** 项目功能发生变化，已有验证 Skill 和功能地图可能过时。
- **具体作用：** 按功能并行检查源码，再由一个真实运行会话逐项验证功能地图；只提交经过证实的修正，避免把产品 Bug 当成测试文档更新。
- **预期产出：** 同步后的验证 Skill、实测记录，至多一个已证明修正的 PR。

```text
/maintain-verification-skill 检查当前验证流程是否仍覆盖真实功能。
```

### [`/create-formal-verification-skill`](pstack/skills/create-formal-verification-skill/README.zh-CN.md) · 创建形式化验证 Skill

- **适用场景：** 并发、重试、状态机、解析器或不安全代码等关键逻辑，普通测试难以穷举。
- **具体作用：** 从代码中找高代价且测试覆盖最弱的性质，按问题选择合适的模型检查或证明工具，而非固定技术栈；生成项目专属验证 Skill，并运行正反例或证明验证。
- **预期产出：** 形式化模型、性质、不变量和可重复的验证入口。

```text
/create-formal-verification-skill 验证重试状态机不会重复产生副作用。
```

### [`/maintain-formal-verification-skill`](pstack/skills/maintain-formal-verification-skill/README.zh-CN.md) · 维护形式化验证 Skill

- **适用场景：** 已经形式化验证的代码经过合并、重构或行为修改。
- **具体作用：** 找出影响已验证代码的提交，同步更新模型、harness、性质与映射，重新运行；把失败区分为验证模型与实现漂移，或真实实现缺陷。
- **预期产出：** 更新的形式化验证结果及明确的失败分类。

```text
/maintain-formal-verification-skill 检查重构后模型是否仍与代码一致。
```

### [`/statechart`](pstack/skills/statechart/README.zh-CN.md) · 形式化模型与证明可视化

- **适用场景：** 需要验证或展示 TLA+ 状态模型或 Lean 4 证明，帮助人理解路径与缺口。
- **具体作用：** 用 TLC 检查 TLA+、分析最短失败路径；对 Lean 4 提取引理、证明树、未证明缺口、失败步骤、原生代码与自定义公理；用 Mermaid 表达，明确可信边界。
- **预期产出：** 状态图、验证报告、反例路径或证明依赖图。

```text
/statechart 把这个 TLA+ 并发模型画出来并找出不变量失败的最短路径。
```

## 持续改进与规则（5）

### [`/correct`](pstack/skills/correct/README.zh-CN.md) · 让重复错误无法再发生

- **适用场景：** Agent 反复犯同一类错误、用户持续纠正相同问题。
- **具体作用：** 从历史中归类错误，从最高可行层级强制规则：架构优先，其次类型、lint/CI、测试，最后才是文档；用真实历史错误验证约束确实能拦住，并维护规则表。
- **预期产出：** 可执行约束和错误类别—防护机制对照表。

```text
/correct 让 Agent 再也不能绕过项目统一鉴权入口。
```

### [`/reflect`](pstack/skills/reflect/README.zh-CN.md) · 复盘并沉淀到现有 Skill

- **适用场景：** 一项工作完成，希望以后不用重新教 Agent 同样的经验。
- **具体作用：** 分析当前会话，提取可长期复用且有证据的教训；找到应该修改的已有 Skill，把经验转成具体编辑，而不是只产出复盘文档。
- **预期产出：** 可复用的 Skill 改进。

```text
/reflect 把这次排查复杂故障的有效做法沉淀下来。
```

### [`/automate-me`](pstack/skills/automate-me/README.zh-CN.md) · 生成个人工作方式 Skill

- **适用场景：** 希望 Agent 理解并复用自己的偏好、习惯和工作方式，而不是重复解释。
- **具体作用：** 检查是否已有个人 -mode Skill，经允许从实际对话和用户补充提取证据；聚类偏好，起草或修订 Skill，用 create-skill 和 unslop 等流程打磨并确认落地。
- **预期产出：** 一份个性化的工作模式 Skill，可持续修订。

```text
/automate-me 总结我写需求和评审代码的习惯，做成个人模式。
```

### [`/no-prose`](pstack/skills/no-prose/README.zh-CN.md) · 减少 Agent 规则文档膨胀

- **适用场景：** 项目有太多散落的规则、文档或 Skill 文字，执行效果不确定。
- **具体作用：** 盘点并分类 Agent 面向的非结构化文字；把能够强制的规则换成代码、类型、lint 和测试，清理无效文字；对剩余文字进行盲测消融，删除没有行为贡献的内容。
- **预期产出：** 更少的提示文字、可执行约束、消融证据。

```text
/no-prose 整理仓库中重复、互斥和无效的 Agent 规则。
```

### [`/no-comments`](pstack/skills/no-comments/README.zh-CN.md) · 审查冗余代码注释

- **适用场景：** 希望审查注释是不是只重复代码、解释过时事实，或在文字中声称约束。
- **具体作用：** 调用专门的 Comment Sicko 审查者，复核并处理成立的发现；对于注释声称的不变量或限制，优先建议用结构、类型或测试编码，而不是无条件删除所有注释。
- **预期产出：** 经过审查的注释调整与更可靠的约束建议。

```text
/no-comments 检查本次改动里自解释代码的冗余注释。
```

## 理解与知识传递（4）

### [`/how`](pstack/skills/how/README.zh-CN.md) · 讲清代码如何运转

- **适用场景：** 想知道子系统运行方式、数据流、模块位置、职责归属或分层。
- **具体作用：** 阅读真实代码和调用路径，解释结构、运行过程和组件边界，按读者的理解顺序呈现。若问题是设计为何如此，使用 why。
- **预期产出：** 架构与运行流程说明、代码定位。

```text
/how 从任务创建到执行结束是如何串起来的？
```

### [`/why`](pstack/skills/why/README.zh-CN.md) · 追溯为什么这么设计

- **适用场景：** 想了解设计动机、技术选型、回归原因或数据阈值，而不是仅仅读当前代码。
- **具体作用：** 阅读提交、PR 讨论、事故记录等真实依据，指出最初决策和后续变化；引用证据，区分记录事实、推断及未知。
- **预期产出：** 有出处的设计理由、权衡和未决问题。

```text
/why 为什么历史上选择了事件驱动，而不是同步调用？
```

### [`/teach`](pstack/skills/teach/README.zh-CN.md) · 把复杂工作讲到真正理解

- **适用场景：** 希望真正理解一项改动或子系统，而不是只听摘要。
- **具体作用：** 组合 how 和 why，从运行机制到设计动机逐层讲解；用清楚的图和小例子把证据连成完整的心智模型。
- **预期产出：** 一份从原理到实践的解释。

```text
/teach 帮我真正理解这个调度系统的演进和运行过程。
```

### [`/bro`](pstack/skills/bro/README.zh-CN.md) · 把上一条解释说成人话

- **适用场景：** 上一条回复术语太多、太长或难以理解。
- **具体作用：** 针对上一条消息，用日常语言重新说明要点，去掉行话，保持原意；不是启动新的研究或重新执行。
- **预期产出：** 朴素、简洁的解释。

```text
/bro 用一句人话解释刚才那段。
```

## 上下文与协作（5）

### [`/recall`](pstack/skills/recall/README.zh-CN.md) · 找回近期工作上下文

- **适用场景：** 开始或恢复某个项目，需要知道最近做了什么、停在哪里。
- **具体作用：** 从相关聊天历史、实时状态和共享记录重建经过；核对报告、历史修复、事故及当前事实，区分过去信息与当前状态。
- **预期产出：** 紧凑的现状简报、已有决策和下一步。

```text
/recall 回顾当前仓库最近 7 天的工作：列出已验证状态、未完成项和下一步。
```

### [`/ketchup`](pstack/skills/ketchup/README.zh-CN.md) · 追平当前聊天的进展

- **适用场景：** 离开一段时间回来，想了解自上次发言以来发生了什么。
- **具体作用：** 汇总当前聊天下的新变更与结果，用朴素文字和小图呈现；逐项列出需要用户决定的事项，使用户不必回翻对话也能判断。
- **预期产出：** 可独立阅读的进度简报与决策清单。

```text
/ketchup 我刚回来，告诉我这段对话有什么进展、哪些需要我拍板。
```

### [`/ketchup-video`](pstack/skills/ketchup-video/README.zh-CN.md) · 用短视频追平进展

- **适用场景：** 想通过简短带字幕的视频了解离开期间的工作。
- **具体作用：** 沿用 ketchup 的进展与决策结构，生成简洁幻灯片、字幕并渲染成短视频；视频下保留待用户决定事项的文字列表。
- **预期产出：** 带字幕的进度视频和文字决策清单；需要相应渲染工具。

```text
/ketchup-video 用简短视频告诉我今天 Agent 做了什么。
```

### [`/show-me-your-work`](pstack/skills/show-me-your-work/README.zh-CN.md) · 记录可审查的决策轨迹

- **适用场景：** 长任务、多阶段变更或无人值守工作，需要稍后检查 Agent 的关键判断。
- **具体作用：** 用 TSV 按决策记录做了什么、为何、证据和结果；默认保存在本地，确有审阅需求才提交；可通过对照会话、交叉模型审查发现遗漏。
- **预期产出：** 可重放、可审计的决策日志。

```text
/show-me-your-work 记录这次重构中每个关键设计选择的原因和验证结果。
```

### [`/make-bot-ui`](pstack/skills/make-bot-ui/README.zh-CN.md) · 用网页操控 Grok Bot

- **适用场景：** 希望制作按钮、仪表盘或网页，通过 webhook 唤醒 Grok Bot。
- **具体作用：** 创建 webhook routine，管理 URL 与 sender key，安全地完成用户需要的密钥交接；在当前电脑托管界面，可按环境配置 Tailscale 暴露，并处理唤醒请求。依赖 Grok Bot 和相应工具。
- **预期产出：** 可触发 Bot 的自定义 UI、webhook 配置及连接说明。

```text
/make-bot-ui 为 Bot 做一个能触发固定任务的控制面板。
```

## 表达与开发规范（3）

### [`/technical-writing`](pstack/skills/technical-writing/README.zh-CN.md) · 分层技术写作标准

- **适用场景：** 编写或审阅技术文档、RFC、README、PR 描述、提交信息。
- **具体作用：** 先选 Diátaxis 文档类型（教程、操作指南、参考、解释），再应用面向读者的 Google 技术写作、STE 明确指令和 Global English 清晰句法；按仓库声音和上下文调整。
- **预期产出：** 结构正确、清楚、少歧义的技术文档。

```text
/technical-writing 审阅本项目 README，让安装、配置和概念解释各归其位。
```

### [`/unslop`](pstack/skills/unslop/README.zh-CN.md) · 去除 AI 味与注水文字

- **适用场景：** 文案、说明或回复读起来像套话、模板或没有信息密度。
- **具体作用：** 识别冗余强调、泛泛段落和机械化句式，保留事实与必要细节，改写成直接、具体、自然的表达。
- **预期产出：** 更接近人类专业表达的精炼文本。

```text
/unslop 去掉这份方案里的空话，但保留真正的决策依据。
```

### [`/typescript-best-practices`](pstack/skills/typescript-best-practices/README.zh-CN.md) · TypeScript 类型与代码规范

- **适用场景：** 阅读或编辑 TS/TSX 文件时，特别是设计类型、边界和状态模型。
- **具体作用：** 将类型系统原则落实到 TypeScript 语法，结合 patterns 参考：语义类型、可辨识联合、穷尽分支、边界解析、避免不安全断言及重复事实来源。
- **预期产出：** 更加类型安全且易维护的 TypeScript 实现。

```text
/typescript-best-practices 检查任务状态类型和接口数据解析。
```

## 工程原则（24）

### [`/principle-attack-the-premise`](pstack/skills/principle-attack-the-premise/README.zh-CN.md) · 质疑共同前提

- **适用场景：** 两个以上基于同一个假设的修复都在同一验证关口失败。
- **具体作用：** 先写清共同前提，用直接实验验证它是否成立，再决定下一轮修改；不要继续堆叠同类补丁。
- **预期产出：** 可证伪的假设及验证结果。

```text
/principle-attack-the-premise 两次解决同步问题都失败了，先验证我们的假设。
```

### [`/principle-boundary-discipline`](pstack/skills/principle-boundary-discipline/README.zh-CN.md) · 系统边界纪律

- **适用场景：** 编写校验、异常处理、CLI、配置、网络或框架适配器。
- **具体作用：** 将输入解析、校验、外部错误转换集中在边界；内部依赖可信类型，将业务逻辑保持为简单纯函数，避免每一层都防御同一问题。
- **预期产出：** 清晰的输入边界和少重复校验的业务逻辑。

```text
/principle-boundary-discipline 把外部 API 参数校验移到入口层。
```

### [`/principle-build-the-lever`](pstack/skills/principle-build-the-lever/README.zh-CN.md) · 先造杠杆再做重复工作

- **适用场景：** 任何非简单的修改、迁移、分析或检查。
- **具体作用：** 优先构建自动完成或证明工作结果的工具，例如 codemod、脚本、生成器或可复用 Skill，而非手工逐个改；使审阅者能重跑。
- **预期产出：** 可复用、可重跑的工具和结果。

```text
/principle-build-the-lever 为全仓 API 迁移写一个可验证的 codemod。
```

### [`/principle-encode-lessons-in-structure`](pstack/skills/principle-encode-lessons-in-structure/README.zh-CN.md) · 把教训编码进结构

- **适用场景：** 发现反复写同一条提示，或用户总纠正同一件事。
- **具体作用：** 将可以强制的规则变成 lint、元数据、类型、运行检查或脚本，而不是继续增加说明文字。
- **预期产出：** 一个会主动防止同类错误的约束。

```text
/principle-encode-lessons-in-structure 不要再提醒禁止直接访问数据库，做成结构约束。
```

### [`/principle-exhaust-the-design-space`](pstack/skills/principle-exhaust-the-design-space/README.zh-CN.md) · 探索设计空间

- **适用场景：** 遇到项目中没有先例的 UI 交互或架构选择。
- **具体作用：** 在承诺某个方案前做 2–3 个竞争原型，摆在一起，以真实观察而非个人先入之见决定。
- **预期产出：** 可比较的备选方案和选择理由。

```text
/principle-exhaust-the-design-space 做三种任务列表交互原型再决定。
```

### [`/principle-experience-first`](pstack/skills/principle-experience-first/README.zh-CN.md) · 用户体验优先

- **适用场景：** 产品、UX 或功能范围存在取舍。
- **具体作用：** 优先选择对用户更自然、更愉快的体验，而非研发最省事的方案；宁可交付较少但打磨好的功能，不堆粗糙功能。
- **预期产出：** 以体验为依据的范围与设计决策。

```text
/principle-experience-first 重新评估付费提示是否打断首次清理体验。
```

### [`/principle-explain-the-number`](pstack/skills/principle-explain-the-number/README.zh-CN.md) · 解释数字背后的因果

- **适用场景：** 测量或报告性能、吞吐、延迟、评估分数前。
- **具体作用：** 找出决定数值的限制因素，核实工作是否真的发生、测量对象是否一致，排除配置、采样或空操作误导。
- **预期产出：** 对数字含义、限制与可信程度的证据。

```text
/principle-explain-the-number 为什么压测吞吐翻倍？先验证测了同样的请求。
```

### [`/principle-fix-root-causes`](pstack/skills/principle-fix-root-causes/README.zh-CN.md) · 修复根因

- **适用场景：** 调试缺陷、失败或异常状态。
- **具体作用：** 将症状追到系统首次偏离正确状态的位置，在源头修复；只有被处理状态确实合法时，额外防御才算合理修复。
- **预期产出：** 首个异常点、根因修复及复现验证。

```text
/principle-fix-root-causes 找出请求重复创建的第一个错误环节。
```

### [`/principle-foundational-thinking`](pstack/skills/principle-foundational-thinking/README.zh-CN.md) · 先夯实基础数据形状

- **适用场景：** 开始编写逻辑，选择核心类型、数据结构、基础设施与并发共享对象。
- **具体作用：** 先把数据结构、所有权和不变量设计正确，让后续逻辑自然且简单；避免在错误基础上堆业务分支。
- **预期产出：** 清晰的核心数据模型和必要的基础结构。

```text
/principle-foundational-thinking 在设计任务状态之前先梳理核心实体。
```

### [`/principle-guard-the-context-window`](pstack/skills/principle-guard-the-context-window/README.zh-CN.md) · 保护上下文窗口

- **适用场景：** 读取超长文件、大输出、重复读取或计划并行任务时。
- **具体作用：** 避免把原始海量文本塞进主上下文；适当将批量工作交给子 Agent，主线程只保留可靠的摘要、证据定位和决策信息。
- **预期产出：** 更低的上下文开销与连续性。

```text
/principle-guard-the-context-window 分析大仓库，主线程只保留关键发现。
```

### [`/principle-laziness-protocol`](pstack/skills/principle-laziness-protocol/README.zh-CN.md) · 克制改造、优先最小解

- **适用场景：** 重构、审查 diff、准备引入新抽象或新层级时。
- **具体作用：** 偏向删除、压缩和最小有效修改；只在有具体需求时引入抽象、额外参数或信号传递。
- **预期产出：** 能解决问题而不过度设计的小型改动。

```text
/principle-laziness-protocol 检查这次重构是否引入了不必要的包装层。
```

### [`/principle-make-operations-idempotent`](pstack/skills/principle-make-operations-idempotent/README.zh-CN.md) · 让操作具备幂等性

- **适用场景：** 命令、生命周期步骤、重试或崩溃恢复可能多次运行。
- **具体作用：** 将操作设计成无论此前部分执行过几次，都收敛到相同目标状态；处理部分完成与重复调用。
- **预期产出：** 具备安全重试和恢复能力的操作。

```text
/principle-make-operations-idempotent 让任务初始化重复执行不会创建多份资源。
```

### [`/principle-migrate-callers-then-delete-legacy-apis`](pstack/skills/principle-migrate-callers-then-delete-legacy-apis/README.zh-CN.md) · 先迁调用方再删旧 API

- **适用场景：** 引入新的内部 API，但仍有旧调用方。
- **具体作用：** 在同一波迁移中找齐并迁移调用方，再删除旧 API，避免遗留长期兼容层；外部公开契约及明确兼容性要求另行处理。
- **预期产出：** 干净的调用链和较少的内部遗留 API。

```text
/principle-migrate-callers-then-delete-legacy-apis 完成内部接口升级后删除旧入口。
```

### [`/principle-minimize-reader-load`](pstack/skills/principle-minimize-reader-load/README.zh-CN.md) · 降低代码读者的认知负担

- **适用场景：** 代码难追踪、跳转层次多、隐藏状态多。
- **具体作用：** 计算从问题到答案要穿过的层数与需要记住的状态；折叠单调用包装、缩小可变状态范围，把关键逻辑放回明确的位置。
- **预期产出：** 容易理解和维护的代码结构。

```text
/principle-minimize-reader-load 简化这个需要跳五层才看懂的链路。
```

### [`/principle-model-the-domain`](pstack/skills/principle-model-the-domain/README.zh-CN.md) · 用领域模型表达业务

- **适用场景：** 状态逻辑分支很多，多个文件重复假设相同数据形状时。
- **具体作用：** 从业务概念、状态、事件、关系和不变量建模，让代码直接表达真实领域，而不是靠散落的条件分支维护隐含规则。
- **预期产出：** 体现领域语义的类型、状态和业务操作。

```text
/principle-model-the-domain 将订单状态机表示成明确的领域模型。
```

### [`/principle-never-block-on-the-human`](pstack/skills/principle-never-block-on-the-human/README.zh-CN.md) · 可逆工作不必等人

- **适用场景：** 面对可以安全撤销的工作，想停下来问用户是否继续。
- **具体作用：** 先自行消除可逆阻塞、收集证据并推进；只有真实产品偏好、不可逆或边界不明确的决策才留给用户。原版原则不意味着可以绕过权限、审批或安全限制。
- **预期产出：** 不断推进的工作成果和真正需要人工决策的事项。

```text
/principle-never-block-on-the-human 自己先完成可逆验证，把有风险的决定留给我。
```

### [`/principle-outcome-oriented-execution`](pstack/skills/principle-outcome-oriented-execution/README.zh-CN.md) · 以目标架构为导向

- **适用场景：** 计划中的重写、迁移和明确划分阶段的工作。
- **具体作用：** 围绕最终期望状态收敛，不为了临时中间状态顺滑而永久堆放一次性兼容胶水；在适当的阶段完成有验证的交付。
- **预期产出：** 向目标架构收敛的迁移结果。

```text
/principle-outcome-oriented-execution 让迁移以新架构完成为目标，不长期保留双路径。
```

### [`/principle-prove-it-works`](pstack/skills/principle-prove-it-works/README.zh-CN.md) · 完成前证明它真的可用

- **适用场景：** 准备宣告任务完成、提交修复或交付成果。
- **具体作用：** 针对真实产物动手验证：运行功能、读取实际结果、检查真实 diff；不以自述、仅通过编译或代理指标代替目标验证。
- **预期产出：** 可检查、可复现的完成证据。

```text
/principle-prove-it-works 别只跑编译，实际操作一次完整的用户流程。
```

### [`/principle-redesign-from-first-principles`](pstack/skills/principle-redesign-from-first-principles/README.zh-CN.md) · 从第一性原理重审设计

- **适用场景：** 新要求需要嵌入既有设计，老结构可能不再适合。
- **具体作用：** 先回到当前需求的基本约束和不变量，问如果从今天重新设计会怎样；比较最简单的整体设计与不断给旧结构补丁的代价。
- **预期产出：** 适合新需求的设计判断，而非机械叠加。

```text
/principle-redesign-from-first-principles 重新审视加入多模态后原任务模型是否仍成立。
```

### [`/principle-separate-before-serializing-shared-state`](pstack/skills/principle-separate-before-serializing-shared-state/README.zh-CN.md) · 先消除共享再考虑串行

- **适用场景：** 多个并发执行者可能写入相同文件、分支、Key 或状态。
- **具体作用：** 先隔离各执行者的写入范围、避免共享；只有确实需要一个共享写入者时，才采用结构化串行化或统一所有权。
- **预期产出：** 较低的竞态风险与明确的数据所有权。

```text
/principle-separate-before-serializing-shared-state 让并行 Agent 使用独立工作树，避免互相覆盖。
```

### [`/principle-sequence-verifiable-units`](pstack/skills/principle-sequence-verifiable-units/README.zh-CN.md) · 将工作切成可验证单元

- **适用场景：** 多步骤改造、批量扫描、迁移、连续提交或堆叠 PR。
- **具体作用：** 把工作切成小的、每一步都有可验证结束状态的单元，每次验证后再进入下一步，使审阅者能顺序复查。
- **预期产出：** 有序的可验证步骤、提交或 PR。

```text
/principle-sequence-verifiable-units 把大重构拆成每一步都能测试的提交。
```

### [`/principle-subtract-before-you-add`](pstack/skills/principle-subtract-before-you-add/README.zh-CN.md) · 先减法再加法

- **适用场景：** 即将添加、重构或重写功能。
- **具体作用：** 先除掉死代码、重复校验和无意义引用，再在更简单的基础上添加或修改功能。
- **预期产出：** 更小、更清晰的实现底座。

```text
/principle-subtract-before-you-add 新增任务类型前先清理无用的旧适配层。
```

### [`/principle-test-behavior-not-implementation`](pstack/skills/principle-test-behavior-not-implementation/README.zh-CN.md) · 测试行为而非实现

- **适用场景：** 编写、修改、审查或保留测试。
- **具体作用：** 断言使用者可以观察到的结果；内部重构而行为不变时测试应继续通过，行为破坏时测试必须失败。
- **预期产出：** 不依赖内部细节、能捕获真实回归的测试。

```text
/principle-test-behavior-not-implementation 把断言内部函数调用次数改成断言用户看到的结果。
```

### [`/principle-type-system-discipline`](pstack/skills/principle-type-system-discipline/README.zh-CN.md) · 用类型系统保证约束

- **适用场景：** 静态类型语言中设计类型、接口、函数签名或编写代码。
- **具体作用：** 让非法状态无法表达，使用具有语义的基础类型、可辨识联合和穷尽分支，在边界解析外部数据，从权威 schema 推导而非复制。
- **预期产出：** 可在编译期或边界上排除错误状态的设计。

```text
/principle-type-system-discipline 用可辨识联合明确任务互斥状态。
```
