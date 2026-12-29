---
name: principle-migrate-callers-then-delete-legacy-apis
description: "Apply when introducing a new internal API while old callers still exist. Migrate callers and delete the old API in the same wave instead of preserving compatibility layers."
disable-model-invocation: true
---

> **中文用途导读：先迁调用方再删旧 API**
>
> 适用场景：引入新的内部 API，但仍有旧调用方。
>
> 具体作用：在同一波迁移中找齐并迁移调用方，再删除旧 API，避免遗留长期兼容层；外部公开契约及明确兼容性要求另行处理。
>
> 预期产出：干净的调用链和较少的内部遗留 API。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Migrate Callers Then Delete Legacy APIs

- Update tests to assert the new contract, and delete tests that only protect pre-refactor implementation details

**When this applies:**
- No external users depend on backward compatibility
- The project can absorb coordinated breaking changes
- The new API is part of a simplification or refactor initiative
