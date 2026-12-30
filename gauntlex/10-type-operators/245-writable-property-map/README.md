# Writable Property Map

## Description

Implement Mutable<T> removing readonly from all top-level properties, preserving value types and optionality.

## Requirements

- Implement Mutable<T> removing readonly from all top-level properties, preserving value types and optionality.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- Mapped types can remove modifiers as well as add them.

## Examples

```text
Mutable<{readonly a:number}> permits reassignment of a.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage3/11_mapped_conditional.ts#L33)
- [Editable source](../../../sources/typescript-training/exercises/stage3/11_mapped_conditional.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage3/11_mapped_conditional.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
