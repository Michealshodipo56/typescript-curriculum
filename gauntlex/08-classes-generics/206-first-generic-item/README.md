# First Generic Item

## Description

Implement first<T>(arr: T[]): T | undefined, returning first element or undefined for empty.

## Requirements

- Implement first<T>(arr: T[]): T | undefined, returning first element or undefined for empty.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- Preserve the element type without assuming an array is nonempty.

## Examples

```text
first(["a","b"]) → "a"; first<number>([]) → undefined.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage2/07_generics.ts#L30)
- [Editable source](../../../sources/typescript-training/exercises/stage2/07_generics.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage2/07_generics.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
