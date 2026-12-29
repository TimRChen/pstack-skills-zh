# 维护形式化验证 Skill（maintain-formal-verification-skill）

**适用场景：** 已经形式化验证的代码经过合并、重构或行为修改。

**具体作用：** 找出影响已验证代码的提交，同步更新模型、harness、性质与映射，重新运行；把失败区分为验证模型与实现漂移，或真实实现缺陷。

**预期产出：** 更新的形式化验证结果及明确的失败分类。

**调用示例：**

```text
/maintain-formal-verification-skill 检查重构后模型是否仍与代码一致。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/maintain-formal-verification-skill/SKILL.md)
