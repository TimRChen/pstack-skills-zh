# 让操作具备幂等性（principle-make-operations-idempotent）

**适用场景：** 命令、生命周期步骤、重试或崩溃恢复可能多次运行。

**具体作用：** 将操作设计成无论此前部分执行过几次，都收敛到相同目标状态；处理部分完成与重复调用。

**预期产出：** 具备安全重试和恢复能力的操作。

**调用示例：**

```text
/principle-make-operations-idempotent 让任务初始化重复执行不会创建多份资源。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/principle-make-operations-idempotent/SKILL.md)
