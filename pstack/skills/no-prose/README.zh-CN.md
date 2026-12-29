# 减少 Agent 规则文档膨胀（no-prose）

**适用场景：** 项目有太多散落的规则、文档或 Skill 文字，执行效果不确定。

**具体作用：** 盘点并分类 Agent 面向的非结构化文字；把能够强制的规则换成代码、类型、lint 和测试，清理无效文字；对剩余文字进行盲测消融，删除没有行为贡献的内容。

**预期产出：** 更少的提示文字、可执行约束、消融证据。

**调用示例：**

```text
/no-prose 整理仓库中重复、互斥和无效的 Agent 规则。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/no-prose/SKILL.md)
