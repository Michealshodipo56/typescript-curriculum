# Shape Variants

## Description

Define Shape as a tagged union: circle has kind circle and radius:number; square has kind square and size:number; rectangle has kind rectangle and width:number,height:number.

## Requirements

- Define Shape as a tagged union: circle has kind circle and radius:number; square has kind square and size:number; rectangle has kind rectangle and width:number,height:number.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- A tag connects each variant to its specific fields.

## Examples

```text
{kind:"circle",radius:3} is Shape; {kind:"circle",size:3} is not.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage2/08_discriminated_unions.ts#L29)
- [Editable source](../../../sources/typescript-training/exercises/stage2/08_discriminated_unions.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage2/08_discriminated_unions.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
