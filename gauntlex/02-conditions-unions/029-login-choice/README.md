# Login Choice

## Description

A login is allowed only when the account is active and not locked.

## Requirements

- Define `loginAllowed(active: boolean, locked: boolean): boolean` in `solution.ts` (export the function or class).
- A login is allowed only when the account is active and not locked.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Negate the lock flag.

## Examples

```text
loginAllowed(true, true) → false
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
