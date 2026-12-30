# Delivery Zone

## Description

Return 500, 1200 or 2500 for the three zones in that order.

## Requirements

- Define `deliveryFee(zone: "local" | "regional" | "remote"): number` in `solution.ts` (export the function or class).
- Return 500, 1200 or 2500 for the three zones in that order.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- A switch can express a small finite mapping.

## Examples

```text
deliveryFee("regional") → 1200
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
