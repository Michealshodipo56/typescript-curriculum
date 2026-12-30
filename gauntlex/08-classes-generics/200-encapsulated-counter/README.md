# Encapsulated Counter

## Description

Implement Counter with private count initially 0, increment(): void adding one, and numeric getter value. Do not expose count directly or a writable setter.

## Requirements

- Implement Counter with private count initially 0, increment(): void adding one, and numeric getter value. Do not expose count directly or a writable setter.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- Only the method should be able to alter private state.

## Examples

```text
const c=new Counter(); c.value → 0; c.increment(); c.value → 1.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage2/06_classes.ts#L18)
- [Editable source](../../../sources/typescript-training/exercises/stage2/06_classes.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage2/06_classes.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
