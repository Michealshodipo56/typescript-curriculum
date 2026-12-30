# Optional URL and Defaults

## Description

Implement buildUrl(path: string, query?: string): string, appending ? and the query when supplied; omitted query leaves path unchanged. Implement repeat(text: string, times = 2): string for nonnegative integer times, defaulting to 2.

## Requirements

- Implement buildUrl(path: string, query?: string): string, appending ? and the query when supplied; omitted query leaves path unchanged. Implement repeat(text: string, times = 2): string for nonnegative integer times, defaulting to 2.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- Test omission separately from an explicitly supplied argument.

## Examples

```text
buildUrl("/notes") → "/notes"; buildUrl("/notes", "page=2") → "/notes?page=2"; repeat("ab") → "abab".
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage1/02_functions.ts#L31)
- [Editable source](../../../sources/typescript-training/exercises/stage1/02_functions.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage1/02_functions.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
