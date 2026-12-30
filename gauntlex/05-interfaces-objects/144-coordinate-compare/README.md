# Coordinate Compare

## Description

Compare coordinates by value, not reference, using exact numeric equality.

## Requirements

- Define `samePoint(a: {x: number; y: number}, b: {x: number; y: number}): boolean` in `solution.ts` (export the function or class).
- Compare coordinates by value, not reference, using exact numeric equality.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Object identity is not coordinate equality.

## Examples

```text
samePoint({x:1,y:2},{x:1,y:2}) → true
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
