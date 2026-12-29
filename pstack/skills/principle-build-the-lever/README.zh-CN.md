# 先造杠杆再做重复工作（principle-build-the-lever）

**适用场景：** 任何非简单的修改、迁移、分析或检查。

**具体作用：** 优先构建自动完成或证明工作结果的工具，例如 codemod、脚本、生成器或可复用 Skill，而非手工逐个改；使审阅者能重跑。

**预期产出：** 可复用、可重跑的工具和结果。

**调用示例：**

```text
/principle-build-the-lever 为全仓 API 迁移写一个可验证的 codemod。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/principle-build-the-lever/SKILL.md)
