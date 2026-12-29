# 先迁调用方再删旧 API（principle-migrate-callers-then-delete-legacy-apis）

**适用场景：** 引入新的内部 API，但仍有旧调用方。

**具体作用：** 在同一波迁移中找齐并迁移调用方，再删除旧 API，避免遗留长期兼容层；外部公开契约及明确兼容性要求另行处理。

**预期产出：** 干净的调用链和较少的内部遗留 API。

**调用示例：**

```text
/principle-migrate-callers-then-delete-legacy-apis 完成内部接口升级后删除旧入口。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md)
