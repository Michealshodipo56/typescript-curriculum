# Flexible Identifier

## Description

Declare id using number | string, initially assign a string. Do not use any or restrict the declared type to one variant.

## Requirements

- Declare id using number | string, initially assign a string. Do not use any or restrict the declared type to one variant.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- Declare the union rather than widening to any.

## Examples

```text
id initially holds "A-42" and its declared type also accepts 42.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage1/03_unions_narrowing.ts#L18)
- [Editable source](../../../sources/typescript-training/exercises/stage1/03_unions_narrowing.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage1/03_unions_narrowing.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
