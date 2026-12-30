# Readonly Property Map

## Description

Implement MyReadonly<T> without built-in Readonly, preserving property types and optionality while making all top-level fields readonly.

## Requirements

- Implement MyReadonly<T> without built-in Readonly, preserving property types and optionality while making all top-level fields readonly.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- A mapped type can add modifiers while keeping the field type.

## Examples

```text
MyReadonly<{a:number}> forbids assigning to a after construction.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage3/11_mapped_conditional.ts#L24)
- [Editable source](../../../sources/typescript-training/exercises/stage3/11_mapped_conditional.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage3/11_mapped_conditional.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
