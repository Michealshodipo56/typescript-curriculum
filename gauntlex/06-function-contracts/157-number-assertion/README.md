# Number Assertion

## Description

Implement assertIsNumber(value: unknown): asserts value is number. Throw Error('expected a number') for non-number values, otherwise return normally.

## Requirements

- Implement assertIsNumber(value: unknown): asserts value is number. Throw Error('expected a number') for non-number values, otherwise return normally.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- A successful assertion narrows the variable for following statements.

## Examples

```text
assertIsNumber(2) returns normally; assertIsNumber("2") throws Error("expected a number").
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage3/10_type_guards.ts#L51)
- [Editable source](../../../sources/typescript-training/exercises/stage3/10_type_guards.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage3/10_type_guards.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
