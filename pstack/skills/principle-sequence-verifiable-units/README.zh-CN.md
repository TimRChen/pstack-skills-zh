# 将工作切成可验证单元（principle-sequence-verifiable-units）

**适用场景：** 多步骤改造、批量扫描、迁移、连续提交或堆叠 PR。

**具体作用：** 把工作切成小的、每一步都有可验证结束状态的单元，每次验证后再进入下一步，使审阅者能顺序复查。

**预期产出：** 有序的可验证步骤、提交或 PR。

**调用示例：**

```text
/principle-sequence-verifiable-units 把大重构拆成每一步都能测试的提交。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/principle-sequence-verifiable-units/SKILL.md)
