# Matrix Diagonal

## Description

Return a union of the main-diagonal elements rather than a numeric trace sum.

## Requirements

- Return a union of the main-diagonal elements rather than a numeric trace sum.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Trace means the union of diagonal entries, not their numeric sum.

### Contract details from the licensed source

The trace of a square matrix is the sum of the elements on its main diagonal.
However, it's difficult to calculate the sum with type system. 
To make things simple, let's return the elements on the main diagonal with union type.

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```ts
type Arr = [
  [1,2],
  [3,4]
]
type Test = Trace<Arr> // expected to be 1 | 4
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/35191-medium-trace/README.md)
- [Editable source](../../../sources/type-challenges/questions/35191-medium-trace/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/35191-medium-trace/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
