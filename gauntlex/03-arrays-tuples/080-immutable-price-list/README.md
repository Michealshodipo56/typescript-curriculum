# Immutable Price List

## Description

Implement total(prices: readonly number[]): number, returning the sum (0 for empty), without mutation.

## Requirements

- Implement total(prices: readonly number[]): number, returning the sum (0 for empty), without mutation.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- The input should not be sorted or altered while calculating the total.

## Examples

```text
total([4,8,2] as const) → 14; total([]) → 0.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage1/04_tuples_enums_const.ts#L38)
- [Editable source](../../../sources/typescript-training/exercises/stage1/04_tuples_enums_const.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage1/04_tuples_enums_const.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
