# Remove Matching Items

## Description

Remove a single excluded value or a list of excluded values from a tuple.

## Requirements

- Remove a single excluded value or a list of excluded values from a tuple.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the type version of Lodash.without, Without<T, U> takes an Array T, number or array U and returns an Array without the elements of U.

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```ts
type Res = Without<[1, 2], 1>; // expected to be [2]
type Res1 = Without<[1, 2, 4, 1, 5], [1, 2]>; // expected to be [4, 5]
type Res2 = Without<[2, 3, 2, 3, 2, 3, 2, 3], [2, 3]>; // expected to be []
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/05117-medium-without/README.md)
- [Editable source](../../../sources/type-challenges/questions/05117-medium-without/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/05117-medium-without/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
