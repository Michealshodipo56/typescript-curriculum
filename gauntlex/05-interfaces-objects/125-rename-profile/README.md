# Rename Profile

## Description

Return a new profile with replacement name and original active status.

## Requirements

- Define `rename(profile: {name: string; active: boolean}, name: string): {name: string; active: boolean}` in `solution.ts` (export the function or class).
- Return a new profile with replacement name and original active status.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Preserve the untouched field.

## Examples

```text
rename({name:"Dan",active:false}, "Ada") → {name:"Ada",active:false}
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
