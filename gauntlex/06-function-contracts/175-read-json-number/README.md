# Read JSON Number

## Description

Parse valid JSON; return a finite number only if the parsed value is numeric. Invalid JSON or any other value gives null.

## Requirements

- Define `readJsonNumber(text: string): number | null` in `solution.ts` (export the function or class).
- Parse valid JSON; return a finite number only if the parsed value is numeric. Invalid JSON or any other value gives null.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Catch parse errors and check the resulting unknown value.

## Examples

```text
readJsonNumber("12") → 12; readJsonNumber("oops") → null
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
