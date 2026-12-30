# Notify Each

## Description

Invoke the callback once per message in order; return no value.

## Requirements

- Define `notifyEach(messages: readonly string[], notify: (message: string) => void): void` in `solution.ts` (export the function or class).
- Invoke the callback once per message in order; return no value.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- A void callback is for side effects.

## Examples

```text
notifyEach(["a","b"], log) → calls log("a"), then log("b")
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
