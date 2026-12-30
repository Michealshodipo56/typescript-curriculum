# Top Scores

## Description

Return up to count largest scores in descending order; count nonnegative integer, input unchanged.

## Requirements

- Define `topScores(scores: readonly number[], count: number): number[]` in `solution.ts` (export the function or class).
- Return up to count largest scores in descending order; count nonnegative integer, input unchanged.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Sort a copy and then take a prefix.

## Examples

```text
topScores([3,9,2,9],3) → [9,9,3]
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
