# Require Text

## Description

Return normally for strings, otherwise throw Error with message "expected text".

## Requirements

- Define `requireText(value: unknown): asserts value is string` in `solution.ts` (export the function or class).
- Return normally for strings, otherwise throw Error with message "expected text".
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- An assertion has no successful value result.

## Examples

```text
requireText(3) → throws Error("expected text")
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
