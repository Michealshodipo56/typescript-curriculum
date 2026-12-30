# Best Order

## Description

Find largest total, retaining first tie; undefined if empty.

## Requirements

- Define `bestOrder(orders: readonly {id: string; total: number}[]): {id: string; total: number} | undefined` in `solution.ts` (export the function or class).
- Find largest total, retaining first tie; undefined if empty.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Update the best only for a higher total.

## Examples

```text
bestOrder([{id:"a",total:3},{id:"b",total:7}]) → {id:"b",total:7}
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
