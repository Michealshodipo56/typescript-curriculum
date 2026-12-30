# Page Window

## Description

Return up to limit items starting at offset; both are nonnegative integers.

## Requirements

- Define `pageWindow(items: readonly number[], offset: number, limit: number): number[]` in `solution.ts` (export the function or class).
- Return up to limit items starting at offset; both are nonnegative integers.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- An endpoint can exceed the length safely.

## Examples

```text
pageWindow([1,2,3,4], 2, 5) → [3,4]
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
