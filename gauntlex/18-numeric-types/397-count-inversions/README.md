# Count Inversions

## Description

Count inverted index pairs with comparison and accumulation, including the supplied negative cases.

## Requirements

- Count inverted index pairs with comparison and accumulation, including the supplied negative cases.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Given an integer array nums, return the number of reverse pairs in the array.

A reverse pair is a pair (i, j) where:

* 0 <= i < j < nums.length and
* nums[i] > nums[j].

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<CountReversePairs<[5, 2, 6, 1]>, 4>>,
  Expect<Equal<CountReversePairs<[1, 2, 3, 4]>, 0>>,
  Expect<Equal<CountReversePairs<[-1, -1]>, 0>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/31447-extreme-countreversepairs/README.md)
- [Editable source](../../../sources/type-challenges/questions/31447-extreme-countreversepairs/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/31447-extreme-countreversepairs/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
