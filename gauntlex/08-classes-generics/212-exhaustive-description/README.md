# Exhaustive Description

## Description

Implement assertNever(x: never): never throwing an Error with prefix unreachable: followed by JSON.stringify(x). Implement describeShape using an exhaustive switch and assertNever in the default arm. Format circle as a circle of radius R, square as a square of size S, rectangle as a W×H rectangle.

## Requirements

- Implement assertNever(x: never): never throwing an Error with prefix unreachable: followed by JSON.stringify(x). Implement describeShape using an exhaustive switch and assertNever in the default arm. Format circle as a circle of radius R, square as a square of size S, rectangle as a W×H rectangle.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- The default arm can reveal missing variants at compile time.

## Examples

```text
describeShape({kind:"square",size:4}) → "a square of size 4".
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage2/08_discriminated_unions.ts#L55)
- [Editable source](../../../sources/typescript-training/exercises/stage2/08_discriminated_unions.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage2/08_discriminated_unions.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
