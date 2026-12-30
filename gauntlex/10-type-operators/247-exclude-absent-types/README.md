# Exclude Absent Types

## Description

Implement MyNonNullable<T> without built-in NonNullable. Remove null and undefined from union inputs; preserve remaining members.

## Requirements

- Implement MyNonNullable<T> without built-in NonNullable. Remove null and undefined from union inputs; preserve remaining members.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- Conditional types can act on each member of a union.

## Examples

```text
MyNonNullable<string | null | undefined> resolves to string.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage3/11_mapped_conditional.ts#L43)
- [Editable source](../../../sources/typescript-training/exercises/stage3/11_mapped_conditional.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage3/11_mapped_conditional.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
