# Index Contacts

## Description

Map each id to its name; last duplicate id wins, including arbitrary string ids.

## Requirements

- Define `indexContacts(users: readonly {id: string; name: string}[]): {[key: string]: string}` in `solution.ts` (export the function or class).
- Map each id to its name; last duplicate id wins, including arbitrary string ids.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Keep dictionary keys separate from object prototype behavior.

## Examples

```text
indexContacts([{id:"x",name:"A"},{id:"x",name:"B"}]) → {x:"B"}
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
