# Parcel Category

## Description

For nonnegative weight return "letter" up to 0.5, "parcel" up to 5, otherwise "freight".

## Requirements

- Define `parcelBand(kg: number): string` in `solution.ts` (export the function or class).
- For nonnegative weight return "letter" up to 0.5, "parcel" up to 5, otherwise "freight".
- Use explicit input and return types where applicable, and do not replace the contract with `any`.
- Do not read from stdin, print debug output or modify input unless the contract requires it.

## Tips

- Check the smallest upper bound first.

## Examples

```text
parcelBand(5) → "parcel"; parcelBand(5.1) → "freight"
```

## Source and scope

Original Gauntlex practice task. No content from the unlicensed external exercise has been copied. The historical slot is retained only for curriculum ordering.
