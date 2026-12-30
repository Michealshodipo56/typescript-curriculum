# Merge Preferences

## Description

Create a new own-property record combining both, with b winning any key conflict.

## Requirements

- Define `mergePreferences(a: {[key: string]: string}, b: {[key: string]: string}): {[key: string]: string}` in `solution.ts` (export the function or class).
- Create a new own-property record combining both, with b winning any key conflict.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Define precedence before merging.

## Examples

```text
mergePreferences({a:"x"}, {a:"y",b:"z"}) → {a:"y",b:"z"}
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
