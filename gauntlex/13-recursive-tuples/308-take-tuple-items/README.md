# Take Tuple Items

## Description

Take the first N tuple elements, or the last absolute-N elements for a negative count, with clipping at array boundaries.

## Requirements

- Take the first N tuple elements, or the last absolute-N elements for a negative count, with clipping at array boundaries.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Negative counts take elements from the end; learn this before full Slice.

### Contract details from the licensed source

Implement a type `Take<N, Arr>` that returns the first `N` elements from an array `Arr`. If `N` is negative, return the last `|N|` elements

For example,

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```ts
type T0 = Take<2, [1, 2, 3]> // [1, 2]
type T1 = Take<3, ['1', 2, true, false]> // ['1', 2, true]
type T2 = Take<-2, [1, 2, 3]> // [2, 3]
type T3 = Take<0, [1, 2, 3]> // []
type T4 = Take<5, [1, 2, 3]> // [1, 2, 3]
type T5 = Take<3, []> // []
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/34286-hard-take-elements/README.md)
- [Editable source](../../../sources/type-challenges/questions/34286-hard-take-elements/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/34286-hard-take-elements/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
