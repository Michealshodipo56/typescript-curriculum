# Unknown String

## Description

Return value only if its runtime type is string; otherwise return empty string.

## Requirements

- Define `stringOrEmpty(value: unknown): string` in `solution.ts` (export the function or class).
- Return value only if its runtime type is string; otherwise return empty string.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Narrow unknown before returning it.

## Examples

```text
stringOrEmpty(9) → ""
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
