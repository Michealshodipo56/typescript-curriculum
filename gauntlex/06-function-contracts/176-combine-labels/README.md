# Combine Labels

## Description

Use combine once if supplied, otherwise join a and b with one space.

## Requirements

- Define `combineLabels(a: string, b: string, combine?: (a: string, b: string) => string): string` in `solution.ts` (export the function or class).
- Use combine once if supplied, otherwise join a and b with one space.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Optional function parameters need a presence check.

## Examples

```text
combineLabels("A","B") → "A B"
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
