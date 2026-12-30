# Price Report

## Description

Return count, sum and mean; empty yields count and sum 0, average null.

## Requirements

- Define `priceReport(prices: readonly number[]): {count: number; sum: number; average: number | null}` in `solution.ts` (export the function or class).
- Return count, sum and mean; empty yields count and sum 0, average null.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Compute shared aggregates just once.

## Examples

```text
priceReport([5,7]) → {count:2,sum:12,average:6}
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
