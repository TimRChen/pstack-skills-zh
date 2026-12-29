# 严谨工程工作模式（poteto-mode）

**适用场景：** 适用于非简单的工程任务，或希望 Agent 按 Poteto 的工作方式执行。

**具体作用：** 先判断任务类型并选择 playbook，把步骤纳入待办；按需调用其他 Skill，使用合适的子 Agent 和模型；重视简单代码、真实验证、清晰文字以及拿得出证据的结果。

**预期产出：** 一个有验证闭环的任务结果，而非泛泛的进度汇报。

**调用示例：**

```text
/poteto-mode 先复现列表滚动漂移，再定位根因并验证修复。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/poteto-mode/SKILL.md)
