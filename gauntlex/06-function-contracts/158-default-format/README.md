# Default Format

## Description

Return value, space, and selected unit. Default to kg if omitted.

## Requirements

- Define `formatUnit(value: number, unit: string = "kg"): string` in `solution.ts` (export the function or class).
- Return value, space, and selected unit. Default to kg if omitted.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Use a default parameter.

## Examples

```text
formatUnit(3) → "3 kg"
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
