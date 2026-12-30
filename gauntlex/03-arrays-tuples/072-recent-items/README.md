# Recent Items

## Description

Return the last count items in original order; count is a nonnegative integer, zero yields empty.

## Requirements

- Define `recentItems(items: readonly string[], count: number): string[]` in `solution.ts` (export the function or class).
- Return the last count items in original order; count is a nonnegative integer, zero yields empty.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Take care with a zero negative slice index.

## Examples

```text
recentItems(["a","b","c"], 2) → ["b","c"]
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
