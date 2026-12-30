# Partition Scores

## Description

Split scores into passing at or above threshold and failing below it; preserve order in both groups.

## Requirements

- Define `partitionScores(scores: readonly number[], threshold: number): {passed: number[]; failed: number[]}` in `solution.ts` (export the function or class).
- Split scores into passing at or above threshold and failing below it; preserve order in both groups.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Route each score to exactly one collection.

## Examples

```text
partitionScores([3,5,1],3) → {passed:[3,5],failed:[1]}
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
