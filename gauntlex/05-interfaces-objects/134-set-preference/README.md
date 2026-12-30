# Set Preference

## Description

Return a new record with key set or replaced; preserve all others.

## Requirements

- Define `setPreference(record: {[key: string]: string}, key: string, value: string): {[key: string]: string}` in `solution.ts` (export the function or class).
- Return a new record with key set or replaced; preserve all others.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Use a computed property key.

## Examples

```text
setPreference({a:"x"}, "b", "y") → {a:"x",b:"y"}
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
