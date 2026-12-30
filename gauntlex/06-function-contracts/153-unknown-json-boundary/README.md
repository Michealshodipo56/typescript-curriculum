# Unknown JSON Boundary

## Description

Implement parseJson(text: string): unknown wrapping JSON.parse. Implement getStringLength(value: unknown): number, returning string length when value is string or zero otherwise; narrow via typeof.

## Requirements

- Implement parseJson(text: string): unknown wrapping JSON.parse. Implement getStringLength(value: unknown): number, returning string length when value is string or zero otherwise; narrow via typeof.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- Untrusted parsed data should be narrowed before property access.

## Examples

```text
getStringLength(parseJson('"hello"')) → 5; getStringLength(parseJson('42')) → 0.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage3/10_type_guards.ts#L22)
- [Editable source](../../../sources/typescript-training/exercises/stage3/10_type_guards.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage3/10_type_guards.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
