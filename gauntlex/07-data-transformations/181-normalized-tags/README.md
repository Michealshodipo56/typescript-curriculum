# Normalized Tags

## Description

Trim each tag and convert to lowercase; drop empty results, then keep first occurrence order.

## Requirements

- Define `normalizeTags(tags: readonly string[]): string[]` in `solution.ts` (export the function or class).
- Trim each tag and convert to lowercase; drop empty results, then keep first occurrence order.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Apply normalization before deduplication.

## Examples

```text
normalizeTags([" A ","a","", "B"]) → ["a","b"]
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
