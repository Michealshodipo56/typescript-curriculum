# Calculate Shape Area

## Description

Given Shape, implement area(s: Shape): number via an exhaustive switch on kind; calculate circle, square or rectangle area using the corresponding dimensions.

## Requirements

- Given Shape, implement area(s: Shape): number via an exhaustive switch on kind; calculate circle, square or rectangle area using the corresponding dimensions.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- Narrow on the discriminator before reading variant-specific fields.

## Examples

```text
area({kind:"rectangle",width:3,height:4}) → 12.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage2/08_discriminated_unions.ts#L42)
- [Editable source](../../../sources/typescript-training/exercises/stage2/08_discriminated_unions.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage2/08_discriminated_unions.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
