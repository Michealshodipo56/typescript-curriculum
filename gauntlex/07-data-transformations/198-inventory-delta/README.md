# Inventory Delta

## Description

Return after minus before for all own keys in either map, omitting zero differences; missing keys count as zero.

## Requirements

- Define `inventoryDelta(before: {[key: string]: number}, after: {[key: string]: number}): {[key: string]: number}` in `solution.ts` (export the function or class).
- Return after minus before for all own keys in either map, omitting zero differences; missing keys count as zero.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Build the union of keys before comparing.

## Examples

```text
inventoryDelta({a:5,b:2},{a:3,c:4}) → {a:-2,b:-2,c:4}
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
