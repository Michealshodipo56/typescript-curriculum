# Text Guard

## Description

Return true for every string, including empty strings, and false for all non-strings.

## Requirements

- Define `isString(value: unknown): value is string` in `solution.ts` (export the function or class).
- Return true for every string, including empty strings, and false for all non-strings.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- The predicate must be accurate in both branches.

## Examples

```text
isString("x") → true; isString("") → true; isString(9) → false
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
