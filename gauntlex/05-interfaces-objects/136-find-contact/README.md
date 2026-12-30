# Find Contact

## Description

Return the first matching object or undefined.

## Requirements

- Define `findContact(users: readonly {id: number; name: string}[], id: number): {id: number; name: string} | undefined` in `solution.ts` (export the function or class).
- Return the first matching object or undefined.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Stop searching once the first match is found.

## Examples

```text
findContact([{id:2,name:"Ada"}], 2) → {id:2,name:"Ada"}
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
