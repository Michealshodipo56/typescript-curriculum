# Apply Rule

## Description

Return the result of invoking rule exactly once with value.

## Requirements

- Define `applyRule(value: number, rule: (n: number) => number): number` in `solution.ts` (export the function or class).
- Return the result of invoking rule exactly once with value.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- The callback determines the transformation.

## Examples

```text
applyRule(3, n => n * 2) → 6
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
