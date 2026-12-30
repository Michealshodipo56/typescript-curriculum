# Filter by Type

## Description

Filter whole tuple elements out by type without splitting union-valued elements.

## Requirements

- Filter whole tuple elements out by type without splitting union-valued elements.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Use a non-distributive membership decision, including never cases.

### Contract details from the licensed source

Implement a type `FilterOut<T, F>` that filters out items of the given type `F` from the tuple `T`.

For example,

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```ts
type Filtered = FilterOut<[1, 2, null, 3], null> // [1, 2, 3]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00399-hard-tuple-filter/README.md)
- [Editable source](../../../sources/type-challenges/questions/00399-hard-tuple-filter/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00399-hard-tuple-filter/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
