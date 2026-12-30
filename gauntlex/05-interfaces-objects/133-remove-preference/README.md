# Remove Preference

## Description

Return a new record without the named own key; input unchanged.

## Requirements

- Define `removePreference(record: {[key: string]: string}, key: string): {[key: string]: string}` in `solution.ts` (export the function or class).
- Return a new record without the named own key; input unchanged.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Work on a copy when deleting.

## Examples

```text
removePreference({a:"x",b:"y"}, "a") → {b:"y"}
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
