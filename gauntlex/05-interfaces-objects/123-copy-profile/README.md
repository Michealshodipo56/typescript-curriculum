# Copy Profile

## Description

Return a distinct shallow object with exactly the same two values.

## Requirements

- Define `copyProfile(profile: {name: string; active: boolean}): {name: string; active: boolean}` in `solution.ts` (export the function or class).
- Return a distinct shallow object with exactly the same two values.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Returning the original reference does not meet the contract.

## Examples

```text
copyProfile({name:"Dan",active:true}) → {name:"Dan",active:true}
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
