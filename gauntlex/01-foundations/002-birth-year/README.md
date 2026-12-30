# Birth Year

## Description

Declare birthYear as an explicitly annotated numeric constant; declare ageIn2026 as number computed from it using year 2026.

## Requirements

- Declare birthYear as an explicitly annotated numeric constant; declare ageIn2026 as number computed from it using year 2026.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.
- Annotate birthYear as number: an inferred numeric literal fails the exact type assertion.

## Tips

- A literal-valued constant and a constant annotated as number can have different static types.

## Examples

```text
birthYear = 2000 → ageIn2026 = 26 (both annotated as number).
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage1/01_basics.ts#L26)
- [Editable source](../../../sources/typescript-training/exercises/stage1/01_basics.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage1/01_basics.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
