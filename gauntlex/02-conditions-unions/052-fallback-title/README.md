# Fallback Title

## Description

Return "Untitled" when title is null or empty; otherwise preserve the original text including spaces.

## Requirements

- Define `displayTitle(title: string | null): string` in `solution.ts` (export the function or class).
- Return "Untitled" when title is null or empty; otherwise preserve the original text including spaces.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Do not trim when the contract says preserve.

## Examples

```text
displayTitle(null) → "Untitled"; displayTitle("  ") → "  "
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
