# Update Price

## Description

Return updated copy with same id and new price; price nonnegative.

## Requirements

- Define `updatePrice(product: {id: string; price: number}, price: number): {id: string; price: number}` in `solution.ts` (export the function or class).
- Return updated copy with same id and new price; price nonnegative.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Preserve identity while changing one property.

## Examples

```text
updatePrice({id:"a",price:3}, 5) → {id:"a",price:5}
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
