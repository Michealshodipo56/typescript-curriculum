# Receipt Lines

## Description

Format each as name, space, x and quantity, in order.

## Requirements

- Define `receiptLines(items: readonly {name: string; quantity: number}[]): string[]` in `solution.ts` (export the function or class).
- Format each as name, space, x and quantity, in order.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Map each item with the same formatting rule.

## Examples

```text
receiptLines([{name:"Pen",quantity:2}]) → ["Pen x2"]
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
