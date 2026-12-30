# Compare Tuple Sizes

## Description

Compare tuple lengths and return 1, 0, or -1.

## Requirements

- Compare tuple lengths and return 1, 0, or -1.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement `CompareArrayLength` to compare two array length(T & U). 

If length of T array is greater than U, return 1;
If length of U array is greater than T, return -1;
If length of T array is equal to U, return 0.

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<CompareArrayLength<[1, 2, 3, 4], [5, 6]>, 1>>,
  Expect<Equal<CompareArrayLength<[1, 2], [3, 4, 5, 6]>, -1>>,
  Expect<Equal<CompareArrayLength<[], []>, 0>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/34007-medium-compare-array-length/README.md)
- [Editable source](../../../sources/type-challenges/questions/34007-medium-compare-array-length/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/34007-medium-compare-array-length/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
