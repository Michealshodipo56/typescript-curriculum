# Exact Type Comparison

## Description

Implement exact type equality, including comparisons involving any and unions.

## Requirements

- Implement exact type equality, including comparisons involving any and unions.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implements the equal operator that returns a boolean for whether the two given types are equal.

## Tips

- Compare ordinary types with never, any and unknown. Check whether a conditional type distributes over a union or compares the union as a whole.

## Examples

```ts
type X1 = 1
type Y1 = 1
type T1 = IsEqual<X1, Y1> // expected to be true

type X2 = 1
type Y2 = 2
type T2 = IsEqual<X2, Y2> // expected to be false
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/19749-medium-isequal/README.md)
- [Editable source](../../../sources/type-challenges/questions/19749-medium-isequal/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/19749-medium-isequal/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
