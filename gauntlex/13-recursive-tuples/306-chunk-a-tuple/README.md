# Chunk a Tuple

## Description

Split a tuple into fixed-size chunks and retain a final short chunk.

## Requirements

- Split a tuple into fixed-size chunks and retain a final short chunk.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Do you know `lodash`? `Chunk` is a very useful function in it, now let's implement it.
`Chunk<T, N>` accepts two required type parameters, the `T` must be a `tuple`, and the `N` must be an `integer >=1`

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```ts
type exp1 = Chunk<[1, 2, 3], 2> // expected to be [[1, 2], [3]]
type exp2 = Chunk<[1, 2, 3], 4> // expected to be [[1, 2, 3]]
type exp3 = Chunk<[1, 2, 3], 1> // expected to be [[1], [2], [3]]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/04499-medium-chunk/README.md)
- [Editable source](../../../sources/type-challenges/questions/04499-medium-chunk/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/04499-medium-chunk/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
