# 记录可审查的决策轨迹（show-me-your-work）

**适用场景：** 长任务、多阶段变更或无人值守工作，需要稍后检查 Agent 的关键判断。

**具体作用：** 用 TSV 按决策记录做了什么、为何、证据和结果；默认保存在本地，确有审阅需求才提交；可通过对照会话、交叉模型审查发现遗漏。

**预期产出：** 可重放、可审计的决策日志。

**调用示例：**

```text
/show-me-your-work 记录这次重构中每个关键设计选择的原因和验证结果。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/show-me-your-work/SKILL.md)
