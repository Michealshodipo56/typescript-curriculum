# Rank Results

## Description

Sort by descending score, retain input order for ties, assign one-based ordinal ranks without mutating input.

## Requirements

- Define `rankResults(rows: readonly {name: string; score: number}[]): {name: string; score: number; rank: number}[]` in `solution.ts` (export the function or class).
- Sort by descending score, retain input order for ties, assign one-based ordinal ranks without mutating input.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Separate sorting from assigning positions.

## Examples

```text
rankResults([{name:"a",score:3},{name:"b",score:5}]) → [{name:"b",score:5,rank:1},{name:"a",score:3,rank:2}]
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
