# Optional Display

## Description

Return nickname when present and nonempty; otherwise return name.

## Requirements

- Define `displayName(user: {name: string; nickname?: string}): string` in `solution.ts` (export the function or class).
- Return nickname when present and nonempty; otherwise return name.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Check the optional value.

## Examples

```text
displayName({name:"Ada"}) → "Ada"
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
