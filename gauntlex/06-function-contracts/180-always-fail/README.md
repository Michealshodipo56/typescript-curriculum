# Always Fail

## Description

Always throw Error with the supplied message; never return normally.

## Requirements

- Define `rejectRequest(reason: string): never` in `solution.ts` (export the function or class).
- Always throw Error with the supplied message; never return normally.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- The never return type describes unreachable continuation.

## Examples

```text
rejectRequest("closed") → throws Error("closed")
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
