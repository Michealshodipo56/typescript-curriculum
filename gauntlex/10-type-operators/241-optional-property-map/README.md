# Optional Property Map

## Description

Implement generic MyPartial<T> from a mapped type without using built-in Partial. Make each field optional while preserving field value types and existing readonly modifiers.

## Requirements

- Implement generic MyPartial<T> from a mapped type without using built-in Partial. Make each field optional while preserving field value types and existing readonly modifiers.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- Map over the original keys and preserve each field's value type.

## Examples

```text
MyPartial<{a:number;b:string}> accepts {}, {a:1}, or {a:1,b:"x"}.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage3/09_utility_types.ts#L84)
- [Editable source](../../../sources/typescript-training/exercises/stage3/09_utility_types.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage3/09_utility_types.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
