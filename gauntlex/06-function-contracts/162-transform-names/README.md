# Transform Names

## Description

Apply transform once per name in order, without changing input.

## Requirements

- Define `transformNames(names: readonly string[], transform: (s: string) => string): string[]` in `solution.ts` (export the function or class).
- Apply transform once per name in order, without changing input.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Map is a higher-order operation.

## Examples

```text
transformNames(["a","b"], s => s.toUpperCase()) → ["A","B"]
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
