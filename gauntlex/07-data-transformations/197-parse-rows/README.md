# Parse Rows

## Description

Parse newline-delimited name:amount pairs; names nonempty without colon, amounts nonnegative integer strings; skip invalid lines and preserve order.

## Requirements

- Define `parseRows(text: string): {name: string; amount: number}[]` in `solution.ts` (export the function or class).
- Parse newline-delimited name:amount pairs; names nonempty without colon, amounts nonnegative integer strings; skip invalid lines and preserve order.
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Validate the whole numeric field before converting.

## Examples

```text
parseRows("tea:12\nbad\npen:5") → [{name:"tea",amount:12},{name:"pen",amount:5}]
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
