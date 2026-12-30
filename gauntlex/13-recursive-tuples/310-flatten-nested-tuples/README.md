# Flatten Nested Tuples

## Description

Flatten nested tuple arrays recursively while retaining non-array values.

## Requirements

- Flatten nested tuple arrays recursively while retaining non-array values.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

In this challenge, you would need to write a type that takes an array and emitted the flatten array type.

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```ts
type flatten = Flatten<[1, 2, [3, 4], [[[5]]]]> // [1, 2, 3, 4, 5]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00459-medium-flatten/README.md)
- [Editable source](../../../sources/type-challenges/questions/00459-medium-flatten/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00459-medium-flatten/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
