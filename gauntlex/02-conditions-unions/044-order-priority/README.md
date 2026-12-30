# Order Priority

## Description

Map choices to "later", "queue" and "now" respectively.

## Requirements

- Define `priorityLabel(priority: "low" | "normal" | "urgent"): string` in `solution.ts` (export the function or class).
- Map choices to "later", "queue" and "now" respectively.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- A literal union prevents unrecognized priorities.

## Examples

```text
priorityLabel("urgent") → "now"
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
