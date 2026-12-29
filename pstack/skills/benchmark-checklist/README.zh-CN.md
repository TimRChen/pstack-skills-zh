# 性能基准可信度检查（benchmark-checklist）

**适用场景：** 要运行 benchmark、报告性能提升或退化、依据测量决定优化时。

**具体作用：** 先明确真正测了什么、限制因素与配置；检查错误、重复性、样本和工作量、端到端相关性，排除测到空操作或不同工作负载的情况。

**预期产出：** 带环境、方法、数据、限制说明的可信性能结论。

**调用示例：**

```text
/benchmark-checklist 核查这次接口延迟下降 40% 是否真实。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/benchmark-checklist/SKILL.md)
