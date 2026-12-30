# Normalize an Identifier

## Description

Implement formatId(id: number | string): string. For a number, prefix # and format to zero decimal places; for a string, trim and uppercase. Narrow with typeof and use no assertion.

## Requirements

- Implement formatId(id: number | string): string. For a number, prefix # and format to zero decimal places; for a string, trim and uppercase. Narrow with typeof and use no assertion.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- Only the narrowed number branch has toFixed; only the string branch has trim.

## Examples

```text
formatId(23) → "#23"; formatId(" ab ") → "AB".
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage1/03_unions_narrowing.ts#L35)
- [Editable source](../../../sources/typescript-training/exercises/stage1/03_unions_narrowing.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage1/03_unions_narrowing.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
