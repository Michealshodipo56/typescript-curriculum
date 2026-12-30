# Unreachable Return

## Description

Implement fail(message: string): never; always throw new Error with the given message.

## Requirements

- Implement fail(message: string): never; always throw new Error with the given message.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- A never-returning function is distinct from one returning undefined.

## Examples

```text
fail("offline") throws an Error with message "offline".
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage1/02_functions.ts#L64)
- [Editable source](../../../sources/typescript-training/exercises/stage1/02_functions.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage1/02_functions.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
