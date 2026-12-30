# Budget Warning

## Description

Return "debt" for negative balance, "zero" for 0, otherwise "positive".

## Requirements

- Define `budgetState(balance: number): string` in `solution.ts` (export the function or class).
- Return "debt" for negative balance, "zero" for 0, otherwise "positive".
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Distinguish equality and sign.

## Examples

```text
budgetState(-0.5) → "debt"
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
