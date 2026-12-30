# Choose Numbers

## Description

Keep values for which predicate returns true, invoking once per input.

## Requirements

- Define `chooseNumbers(values: readonly number[], predicate: (n: number) => boolean): number[]` in `solution.ts` (export the function or class).
- Keep values for which predicate returns true, invoking once per input.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- A predicate selects elements without transforming them.

## Examples

```text
chooseNumbers([1,2,3], n => n > 1) → [2,3]
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
