# Describe a Union Value

## Description

Implement describeValue(value: Date | string[] | string): string. Date → ISO string; array → list of N items; string → uppercase. Use instanceof Date and Array.isArray.

## Requirements

- Implement describeValue(value: Date | string[] | string): string. Date → ISO string; array → list of N items; string → uppercase. Use instanceof Date and Array.isArray.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- Check distinct runtime shapes before using string methods.

## Examples

```text
describeValue(["a","b"]) → "list of 2 items"; describeValue("abc") → "ABC".
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage3/10_type_guards.ts#L64)
- [Editable source](../../../sources/typescript-training/exercises/stage3/10_type_guards.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage3/10_type_guards.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
