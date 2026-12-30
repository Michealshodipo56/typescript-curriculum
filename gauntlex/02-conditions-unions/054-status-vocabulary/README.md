# Status Vocabulary

## Description

Declare Status with exactly the three literals idle, loading and success. Declare currentStatus: Status initialized to idle.

## Requirements

- Declare Status with exactly the three literals idle, loading and success. Declare currentStatus: Status initialized to idle.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- A literal is more specific than the broad string type.

## Examples

```text
currentStatus is "idle"; "loading" and "success" are accepted; "failed" is rejected by the type checker.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage1/03_unions_narrowing.ts#L25)
- [Editable source](../../../sources/typescript-training/exercises/stage1/03_unions_narrowing.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage1/03_unions_narrowing.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
