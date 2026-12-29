# 质疑共同前提（principle-attack-the-premise）

**适用场景：** 两个以上基于同一个假设的修复都在同一验证关口失败。

**具体作用：** 先写清共同前提，用直接实验验证它是否成立，再决定下一轮修改；不要继续堆叠同类补丁。

**预期产出：** 可证伪的假设及验证结果。

**调用示例：**

```text
/principle-attack-the-premise 两次解决同步问题都失败了，先验证我们的假设。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/principle-attack-the-premise/SKILL.md)
