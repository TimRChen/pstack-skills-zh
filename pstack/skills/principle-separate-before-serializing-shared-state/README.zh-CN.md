# 先消除共享再考虑串行（principle-separate-before-serializing-shared-state）

**适用场景：** 多个并发执行者可能写入相同文件、分支、Key 或状态。

**具体作用：** 先隔离各执行者的写入范围、避免共享；只有确实需要一个共享写入者时，才采用结构化串行化或统一所有权。

**预期产出：** 较低的竞态风险与明确的数据所有权。

**调用示例：**

```text
/principle-separate-before-serializing-shared-state 让并行 Agent 使用独立工作树，避免互相覆盖。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/principle-separate-before-serializing-shared-state/SKILL.md)
