# Merge Tallies

## Description

Add own enumerable values per key across both maps, treating missing keys as zero.

## Requirements

- Define `mergeTallies(a: {[key: string]: number}, b: {[key: string]: number}): {[key: string]: number}` in `solution.ts` (export the function or class).
- Add own enumerable values per key across both maps, treating missing keys as zero.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Unlike overwrite, each collision is summed.

## Examples

```text
mergeTallies({a:2},{a:3,b:1}) → {a:5,b:1}
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
