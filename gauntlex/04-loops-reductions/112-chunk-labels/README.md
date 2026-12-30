# Chunk Labels

## Description

Group consecutive items into chunks of positive integer size; final short chunk is retained.

## Requirements

- Define `chunkLabels(items: readonly string[], size: number): string[][]` in `solution.ts` (export the function or class).
- Group consecutive items into chunks of positive integer size; final short chunk is retained.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Advance by the chunk size.

## Examples

```text
chunkLabels(["a","b","c"], 2) → [["a","b"],["c"]]
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
