# Middle Tuple Positions

## Description

Return one or two middle elements as a tuple, depending on input length parity.

## Requirements

- Return one or two middle elements as a tuple, depending on input length parity.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Get the middle element of the array by implementing a `GetMiddleElement` method, represented by an array

> If the length of the array is odd, return the middle element
> If the length of the array is even, return the middle two elements

For example

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```ts
  type simple1 = GetMiddleElement<[1, 2, 3, 4, 5]>, // expected to be [3]
  type simple2 = GetMiddleElement<[1, 2, 3, 4, 5, 6]> // expected to be [3, 4]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/09896-medium-get-middle-element/README.md)
- [Editable source](../../../sources/type-challenges/questions/09896-medium-get-middle-element/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/09896-medium-get-middle-element/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
