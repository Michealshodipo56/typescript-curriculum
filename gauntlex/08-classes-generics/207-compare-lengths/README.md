# Compare Lengths

## Description

Implement longer with a generic type constrained to a numeric length property. Accept two values of T and return the one with greater length; ties return first.

## Requirements

- Implement longer with a generic type constrained to a numeric length property. Accept two values of T and return the one with greater length; ties return first.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- The constraint is the minimum capability the implementation needs.

## Examples

```text
longer("cat", "lion") → "lion"; longer("ab","cd") → "ab".
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage2/07_generics.ts#L40)
- [Editable source](../../../sources/typescript-training/exercises/stage2/07_generics.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage2/07_generics.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
