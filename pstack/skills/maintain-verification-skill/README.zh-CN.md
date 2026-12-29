# 维护行为验证 Skill（maintain-verification-skill）

**适用场景：** 项目功能发生变化，已有验证 Skill 和功能地图可能过时。

**具体作用：** 按功能并行检查源码，再由一个真实运行会话逐项验证功能地图；只提交经过证实的修正，避免把产品 Bug 当成测试文档更新。

**预期产出：** 同步后的验证 Skill、实测记录，至多一个已证明修正的 PR。

**调用示例：**

```text
/maintain-verification-skill 检查当前验证流程是否仍覆盖真实功能。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/maintain-verification-skill/SKILL.md)
