# First Tuple Position

## Description

Extract the first element and return never for an empty tuple.

## Requirements

- Extract the first element and return never for an empty tuple.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement a generic `First<T>` that takes an Array `T` and returns its first element's type.

## Tips

- Work out a small input using its exact literal types. Consider constraints before selecting or transforming members.

## Examples

```ts
type arr1 = ['a', 'b', 'c']
type arr2 = [3, 2, 1]

type head1 = First<arr1> // expected to be 'a'
type head2 = First<arr2> // expected to be 3
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00014-easy-first/README.md)
- [Editable source](../../../sources/type-challenges/questions/00014-easy-first/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00014-easy-first/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
