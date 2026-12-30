# Sort Numeric Tuples

## Description

Sort natural-number tuples in ascending or descending order; retain large-number/float support as extensions.

## Requirements

- Sort natural-number tuples in ascending or descending order; retain large-number/float support as extensions.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Treat decimal/very large-number extensions separately from the core tested integer sorting.

### Contract details from the licensed source

In this challenge, you are required to sort natural number arrays in either ascend order or descent order.

Ascend order examples:


The `Sort` type should also accept a boolean type. When it is `true`, the sorted result should be in descent order. Some examples:



Extra challenges:
1. Support natural numbers with 15+ digits.
2. Support float numbers.

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

```ts
Sort<[]> // []
Sort<[1]> // [1]
Sort<[2, 4, 7, 6, 6, 6, 5, 8, 9]> //  [2, 4, 5, 6, 6, 6, 7, 8, 9]
```

```ts
Sort<[3, 2, 1], true> // [3, 2, 1]
Sort<[3, 2, 0, 1, 0, 0, 0], true> // [3, 2, 1, 0, 0, 0, 0]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00741-extreme-sort/README.md)
- [Editable source](../../../sources/type-challenges/questions/00741-extreme-sort/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00741-extreme-sort/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
