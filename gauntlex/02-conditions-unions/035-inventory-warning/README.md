# Inventory Warning

## Description

For nonnegative integer stock return "empty" at zero, "reorder" from 1–4, and "ready" otherwise.

## Requirements

- Define `stockStatus(qty: number): string` in `solution.ts` (export the function or class).
- For nonnegative integer stock return "empty" at zero, "reorder" from 1–4, and "ready" otherwise.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Treat zero as its own state.

## Examples

```text
stockStatus(0) → "empty"; stockStatus(4) → "reorder"
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
