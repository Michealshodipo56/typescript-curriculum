# Ticket Summary

## Description

Return "#ID open" or "#ID closed" with ID replaced by the integer id.

## Requirements

- Define `ticketSummary(ticket: {id: number; open: boolean}): string` in `solution.ts` (export the function or class).
- Return "#ID open" or "#ID closed" with ID replaced by the integer id.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Use the boolean to select the status label.

## Examples

```text
ticketSummary({id:3,open:false}) → "#3 closed"
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
