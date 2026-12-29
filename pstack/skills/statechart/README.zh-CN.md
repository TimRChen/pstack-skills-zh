# 形式化模型与证明可视化（statechart）

**适用场景：** 需要验证或展示 TLA+ 状态模型或 Lean 4 证明，帮助人理解路径与缺口。

**具体作用：** 用 TLC 检查 TLA+、分析最短失败路径；对 Lean 4 提取引理、证明树、未证明缺口、失败步骤、原生代码与自定义公理；用 Mermaid 表达，明确可信边界。

**预期产出：** 状态图、验证报告、反例路径或证明依赖图。

**调用示例：**

```text
/statechart 把这个 TLA+ 并发模型画出来并找出不变量失败的最短路径。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/statechart/SKILL.md)
