# Remove Final Item

## Description

Remove the last tuple element; its Shift, Push, and Unshift extras are already covered as separate units.

## Requirements

- Remove the last tuple element; its Shift, Push, and Unshift extras are already covered as separate units.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

> TypeScript 4.0 is recommended in this challenge

Implement a generic `Pop<T>` that takes an Array `T` and returns an Array without it's last element.

For example



**Extra**: Similarly, can you implement `Shift`, `Push` and `Unshift` as well?

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```ts
type arr1 = ['a', 'b', 'c', 'd']
type arr2 = [3, 2, 1]

type re1 = Pop<arr1> // expected to be ['a', 'b', 'c']
type re2 = Pop<arr2> // expected to be [3, 2]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00016-medium-pop/README.md)
- [Editable source](../../../sources/type-challenges/questions/00016-medium-pop/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00016-medium-pop/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
