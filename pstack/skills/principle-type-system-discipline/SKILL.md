---
name: principle-type-system-discipline
description: "Apply when designing types, reviewing a function signature, or writing code in any statically-typed language. Make illegal states unrepresentable, brand semantic primitives, parse external data at boundaries, exhaust variants, derive from authoritative schemas."
disable-model-invocation: true
---

> **中文用途导读：用类型系统保证约束**
>
> 适用场景：静态类型语言中设计类型、接口、函数签名或编写代码。
>
> 具体作用：让非法状态无法表达，使用具有语义的基础类型、可辨识联合和穷尽分支，在边界解析外部数据，从权威 schema 推导而非复制。
>
> 预期产出：可在编译期或边界上排除错误状态的设计。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Type System Discipline

Make the compiler reject impossible states, mismatched primitives, and unhandled variants.

- **Brand semantic primitives.** If two arguments share a primitive type but mean different things, give each its own type. Validate once at creation.
- **External data is untyped until parsed.** JSON, RPC payloads, CLI args, config, environment variables, and database rows go through a parse function at the boundary that returns the typed model.
- **Derive types from authoritative schemas.** When a schema file owns a shape, derive the type from it instead of hand-rolling a parallel one.

For TypeScript syntax, see the **typescript-best-practices** skill.
