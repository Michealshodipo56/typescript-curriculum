# Activate Profile

## Description

Return a new profile with active set to true, leaving input unchanged.

## Requirements

- Define `activate(profile: {name: string; active: boolean}): {name: string; active: boolean}` in `solution.ts` (export the function or class).
- Return a new profile with active set to true, leaving input unchanged.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Copy before overriding one field.

## Examples

```text
activate({name:"Dan",active:false}) → {name:"Dan",active:true}
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
