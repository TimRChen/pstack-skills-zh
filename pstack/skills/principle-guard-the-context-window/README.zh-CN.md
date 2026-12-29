# 保护上下文窗口（principle-guard-the-context-window）

**适用场景：** 读取超长文件、大输出、重复读取或计划并行任务时。

**具体作用：** 避免把原始海量文本塞进主上下文；适当将批量工作交给子 Agent，主线程只保留可靠的摘要、证据定位和决策信息。

**预期产出：** 更低的上下文开销与连续性。

**调用示例：**

```text
/principle-guard-the-context-window 分析大仓库，主线程只保留关键发现。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/principle-guard-the-context-window/SKILL.md)
