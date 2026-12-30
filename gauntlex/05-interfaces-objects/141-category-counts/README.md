# Category Counts

## Description

Return occurrence counts for each distinct string as own keys, including unusual keys like constructor.

## Requirements

- Define `categoryCounts(categories: readonly string[]): {[key: string]: number}` in `solution.ts` (export the function or class).
- Return occurrence counts for each distinct string as own keys, including unusual keys like constructor.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Do not read inherited prototype properties as counts.

## Examples

```text
categoryCounts(["a","b","a"]) → {a:2,b:1}
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
