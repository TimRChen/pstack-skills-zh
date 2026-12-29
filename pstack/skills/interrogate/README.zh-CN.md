# 对抗式、多模型审查（interrogate）

**适用场景：** 想挑战一项设计、变更或 PR，寻找普通 review 容易漏看的问题。

**具体作用：** 给多个审查者统一问题与攻击面，让它们独立尝试找反例；主 Agent 复查每个发现，只有被运行证据证明的发现才保留。

**预期产出：** 经过验证的缺陷、复现方式及影响，不把猜想当事实。

**调用示例：**

```text
/interrogate 对这次并发状态修改做对抗性评审。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/interrogate/SKILL.md)
