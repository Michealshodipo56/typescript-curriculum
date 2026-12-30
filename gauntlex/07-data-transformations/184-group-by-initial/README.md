# Group By Initial

## Description

Group nonempty ASCII names by uppercase first letter; ignore empty names, preserve group order within each array.

## Requirements

- Define `groupInitials(names: readonly string[]): {[key: string]: string[]}` in `solution.ts` (export the function or class).
- Group nonempty ASCII names by uppercase first letter; ignore empty names, preserve group order within each array.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Initialize a new group as needed.

## Examples

```text
groupInitials(["Ada","adam","Ben"]) → {A:["Ada","adam"],B:["Ben"]}
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
