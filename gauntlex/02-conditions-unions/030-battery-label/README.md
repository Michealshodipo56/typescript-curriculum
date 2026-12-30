# Battery Label

## Description

For percent between 0 and 100 inclusive return "low" below 20, "full" at 100, and "normal" otherwise.

## Requirements

- Define `batteryLabel(percent: number): string` in `solution.ts` (export the function or class).
- For percent between 0 and 100 inclusive return "low" below 20, "full" at 100, and "normal" otherwise.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Order the boundary checks carefully.

## Examples

```text
batteryLabel(20) → "normal"; batteryLabel(100) → "full"
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
