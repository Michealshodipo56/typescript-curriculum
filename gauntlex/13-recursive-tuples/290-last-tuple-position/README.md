# Last Tuple Position

## Description

Extract the last element, returning never for an empty tuple.

## Requirements

- Extract the last element, returning never for an empty tuple.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

> TypeScript 4.0 is recommended in this challenge

Implement a generic `Last<T>` that takes an Array `T` and returns its last element.

For example

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```ts
type arr1 = ['a', 'b', 'c']
type arr2 = [3, 2, 1]

type tail1 = Last<arr1> // expected to be 'c'
type tail2 = Last<arr2> // expected to be 1
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00015-medium-last/README.md)
- [Editable source](../../../sources/type-challenges/questions/00015-medium-last/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00015-medium-last/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
