# Compose Rules

## Description

Return a function that applies first then second.

## Requirements

- Define `composeRules(first: (n: number) => number, second: (n: number) => number): (n: number) => number` in `solution.ts` (export the function or class).
- Return a function that applies first then second.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Capture both operations in a closure.

## Examples

```text
composeRules(n => n + 1,n => n * 2)(3) → 8
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
