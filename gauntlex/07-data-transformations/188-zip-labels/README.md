# Zip Labels

## Description

Pair items at matching indices up to the shorter array length.

## Requirements

- Define `zipLabels(labels: readonly string[], scores: readonly number[]): {label: string; score: number}[]` in `solution.ts` (export the function or class).
- Pair items at matching indices up to the shorter array length.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Choose a safe length before indexing both arrays.

## Examples

```text
zipLabels(["a","b"],[5]) → [{label:"a",score:5}]
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
