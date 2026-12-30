# One Compass Vocabulary

## Description

Declare DIRECTIONS as a readonly tuple of north, south, east, west in that order using as const. Derive CompassDirection from that value, not from a duplicated list.

## Requirements

- Declare DIRECTIONS as a readonly tuple of north, south, east, west in that order using as const. Derive CompassDirection from that value, not from a duplicated list.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- Derive types from a readonly value, instead of repeating the allowed values.

## Examples

```text
DIRECTIONS has four literals; CompassDirection accepts "north" but not "up".
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage1/04_tuples_enums_const.ts#L49)
- [Editable source](../../../sources/typescript-training/exercises/stage1/04_tuples_enums_const.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage1/04_tuples_enums_const.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
