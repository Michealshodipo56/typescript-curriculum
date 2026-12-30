# First Satisfying

## Description

Return first matching value and stop calling predicate afterward; undefined if none match.

## Requirements

- Define `firstSatisfying(values: readonly number[], predicate: (n: number) => boolean): number | undefined` in `solution.ts` (export the function or class).
- Return first matching value and stop calling predicate afterward; undefined if none match.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Do not filter the whole array when first match suffices.

## Examples

```text
firstSatisfying([1,4,6], n => n > 3) → 4
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
