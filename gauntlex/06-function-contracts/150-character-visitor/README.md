# Character Visitor

## Description

Implement forEachChar(text: string, callback: (char: string,index: number) => void): void; call callback once per string position with character and zero-based index, in order.

## Requirements

- Implement forEachChar(text: string, callback: (char: string,index: number) => void): void; call callback once per string position with character and zero-based index, in order.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- The callback receives both the character and its position.

## Examples

```text
forEachChar("ab", callback) invokes callback("a", 0) then callback("b", 1).
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage1/02_functions.ts#L53)
- [Editable source](../../../sources/typescript-training/exercises/stage1/02_functions.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage1/02_functions.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
