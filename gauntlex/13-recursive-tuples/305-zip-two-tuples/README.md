# Zip Two Tuples

## Description

Zip two tuples until the shorter input is exhausted.

## Requirements

- Zip two tuples until the shorter input is exhausted.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

In This Challenge, You should implement a type `Zip<T, U>`, T and U must be `Tuple`

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```ts
type exp = Zip<[1, 2], [true, false]> // expected to be [[1, true], [2, false]]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/04471-medium-zip/README.md)
- [Editable source](../../../sources/type-challenges/questions/04471-medium-zip/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/04471-medium-zip/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
