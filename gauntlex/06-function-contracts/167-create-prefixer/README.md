# Create Prefixer

## Description

Return a reusable function that prepends the captured prefix exactly.

## Requirements

- Define `createPrefixer(prefix: string): (text: string) => string` in `solution.ts` (export the function or class).
- Return a reusable function that prepends the captured prefix exactly.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Return a function rather than a string.

## Examples

```text
createPrefixer("ID-")("42") → "ID-42"
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
