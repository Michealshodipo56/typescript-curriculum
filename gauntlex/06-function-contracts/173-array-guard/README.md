# Array Guard

## Description

Return true for dense arrays whose every item is a string, including empty arrays; reject holes and non-arrays.

## Requirements

- Define `isStringArray(value: unknown): value is string[]` in `solution.ts` (export the function or class).
- Return true for dense arrays whose every item is a string, including empty arrays; reject holes and non-arrays.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Inspect every index, not simply Array.isArray.

## Examples

```text
isStringArray(["a",3]) → false
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
