# Unzip Scores

## Description

Separate fields into two parallel arrays in original order.

## Requirements

- Define `unzipScores(rows: readonly {label: string; score: number}[]): {labels: string[]; scores: number[]}` in `solution.ts` (export the function or class).
- Separate fields into two parallel arrays in original order.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Each input contributes one item to each output.

## Examples

```text
unzipScores([{label:"a",score:5}]) → {labels:["a"],scores:[5]}
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
