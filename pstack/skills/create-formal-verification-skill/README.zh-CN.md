# 创建形式化验证 Skill（create-formal-verification-skill）

**适用场景：** 并发、重试、状态机、解析器或不安全代码等关键逻辑，普通测试难以穷举。

**具体作用：** 从代码中找高代价且测试覆盖最弱的性质，按问题选择合适的模型检查或证明工具，而非固定技术栈；生成项目专属验证 Skill，并运行正反例或证明验证。

**预期产出：** 形式化模型、性质、不变量和可重复的验证入口。

**调用示例：**

```text
/create-formal-verification-skill 验证重试状态机不会重复产生副作用。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/create-formal-verification-skill/SKILL.md)
