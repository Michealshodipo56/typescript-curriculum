# Build a Numeric Range Union

## Description

Produce an inclusive union of integer literals in a range.

## Requirements

- Produce an inclusive union of integer literals in a range.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Sometimes we want to limit the range of numbers...
For examples.

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

```ts
type result = NumberRange<2 , 9> //  | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/08640-medium-number-range/README.md)
- [Editable source](../../../sources/type-challenges/questions/08640-medium-number-range/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/08640-medium-number-range/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
