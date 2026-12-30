# Schedule Conflict

## Description

Determine whether valid half-open time intervals share positive duration; adjacent intervals do not overlap.

## Requirements

- Define `overlaps(startA: number, endA: number, startB: number, endB: number): boolean` in `solution.ts` (export the function or class).
- Determine whether valid half-open time intervals share positive duration; adjacent intervals do not overlap.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Compare the end of each interval with the other start.

## Examples

```text
overlaps(1, 3, 3, 5) → false; overlaps(1, 3, 2, 4) → true
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
