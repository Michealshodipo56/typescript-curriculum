# Sum By Category

## Description

Accumulate amounts by category, including repeated arbitrary string keys.

## Requirements

- Define `sumByCategory(rows: readonly {category: string; amount: number}[]): {[key: string]: number}` in `solution.ts` (export the function or class).
- Accumulate amounts by category, including repeated arbitrary string keys.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Use own-key checks or a prototype-free dictionary.

## Examples

```text
sumByCategory([{category:"a",amount:2},{category:"a",amount:4}]) → {a:6}
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
