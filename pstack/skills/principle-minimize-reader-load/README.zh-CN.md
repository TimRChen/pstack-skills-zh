# 降低代码读者的认知负担（principle-minimize-reader-load）

**适用场景：** 代码难追踪、跳转层次多、隐藏状态多。

**具体作用：** 计算从问题到答案要穿过的层数与需要记住的状态；折叠单调用包装、缩小可变状态范围，把关键逻辑放回明确的位置。

**预期产出：** 容易理解和维护的代码结构。

**调用示例：**

```text
/principle-minimize-reader-load 简化这个需要跳五层才看懂的链路。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/principle-minimize-reader-load/SKILL.md)
