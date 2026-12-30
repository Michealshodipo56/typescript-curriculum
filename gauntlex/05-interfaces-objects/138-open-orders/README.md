# Open Orders

## Description

Return only open orders in original order; input unchanged.

## Requirements

- Define `openOrders(orders: readonly {id: string; open: boolean}[]): {id: string; open: boolean}[]` in `solution.ts` (export the function or class).
- Return only open orders in original order; input unchanged.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Filtering and copying are different from editing objects.

## Examples

```text
openOrders([{id:"a",open:false},{id:"b",open:true}]) → [{id:"b",open:true}]
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
