# 系统边界纪律（principle-boundary-discipline）

**适用场景：** 编写校验、异常处理、CLI、配置、网络或框架适配器。

**具体作用：** 将输入解析、校验、外部错误转换集中在边界；内部依赖可信类型，将业务逻辑保持为简单纯函数，避免每一层都防御同一问题。

**预期产出：** 清晰的输入边界和少重复校验的业务逻辑。

**调用示例：**

```text
/principle-boundary-discipline 把外部 API 参数校验移到入口层。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/principle-boundary-discipline/SKILL.md)
