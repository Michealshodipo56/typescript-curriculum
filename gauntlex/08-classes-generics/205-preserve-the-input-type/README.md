# Preserve the Input Type

## Description

Implement identity<T>(value: T): T, returning exactly the supplied value while preserving its type.

## Requirements

- Implement identity<T>(value: T): T, returning exactly the supplied value while preserving its type.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- The type parameter relates the input to output.

## Examples

```text
identity(42) returns 42; identity("hello") returns "hello" with the respective inferred types.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage2/07_generics.ts#L20)
- [Editable source](../../../sources/typescript-training/exercises/stage2/07_generics.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage2/07_generics.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
