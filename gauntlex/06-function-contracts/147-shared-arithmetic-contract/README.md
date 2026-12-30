# Shared Arithmetic Contract

## Description

Define MathOp as a function type taking two numbers and returning a number; declare add and multiply as const arrow functions of that type.

## Requirements

- Define MathOp as a function type taking two numbers and returning a number; declare add and multiply as const arrow functions of that type.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- A shared function type should enforce the same argument and result types in both values.

## Examples

```text
add(3, 4) → 7; multiply(3, 4) → 12.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage1/02_functions.ts#L18)
- [Editable source](../../../sources/typescript-training/exercises/stage1/02_functions.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage1/02_functions.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
