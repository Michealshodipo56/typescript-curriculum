# Build Menu

## Description

Group entries by section, preserving first-seen section order and labels in original order.

## Requirements

- Define `buildMenu(items: readonly {section: string; label: string}[]): {section: string; labels: string[]}[]` in `solution.ts` (export the function or class).
- Group entries by section, preserving first-seen section order and labels in original order.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Keep an ordered list and lookup per group.

## Examples

```text
buildMenu([{section:"X",label:"A"},{section:"X",label:"B"}]) → [{section:"X",labels:["A","B"]}]
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
