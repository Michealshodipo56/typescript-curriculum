# Typed Cache

## Description

Create a class with private Map<string, number> state, set(key: string,value: number): void, get(key: string): number | undefined, and clear(): void; instances independent.

## Requirements

- Define `class ReadingCache` in `solution.ts` (export the function or class).
- Create a class with private Map<string, number> state, set(key: string,value: number): void, get(key: string): number | undefined, and clear(): void; instances independent.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- A missing entry must differ from a stored zero.

## Examples

```text
const c=new ReadingCache(); c.set("x",0); c.get("x") → 0; c.clear(); c.get("x") → undefined
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
