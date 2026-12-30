# Read Safe Index

## Description

Return the item at a nonnegative integer index; otherwise return undefined.

## Requirements

- Define `readAt(items: readonly string[], index: number): string | undefined` in `solution.ts` (export the function or class).
- Return the item at a nonnegative integer index; otherwise return undefined.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Reject fractional and out-of-range positions.

## Examples

```text
readAt(["a"], -1) → undefined
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
