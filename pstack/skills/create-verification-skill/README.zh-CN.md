# 为项目建立行为验证 Skill（create-verification-skill）

**适用场景：** 项目没有脚本化验证入口，无法像真实用户一样证明 UI、CLI 或服务功能。

**具体作用：** 优先调研仓库现有命令、框架和功能，而不是反复问用户；为项目生成本地 verify Skill，建立功能地图与真实操作路径，再实际执行证明 Skill 可用。

**预期产出：** 项目专属验证 Skill、功能地图、运行证据及维护入口。

**调用示例：**

```text
/create-verification-skill 给项目建立能真实操作主要功能的验证流程。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/create-verification-skill/SKILL.md)
