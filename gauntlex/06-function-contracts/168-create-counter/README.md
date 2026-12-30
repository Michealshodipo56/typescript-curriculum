# Create Counter

## Description

Return a function that yields start on first call and then increments by one per call; independent instances.

## Requirements

- Define `createCounter(start: number): () => number` in `solution.ts` (export the function or class).
- Return a function that yields start on first call and then increments by one per call; independent instances.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Capture mutable state in the closure.

## Examples

```text
const next=createCounter(4); next() → 4; next() → 5
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
