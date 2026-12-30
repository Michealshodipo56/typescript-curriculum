# Build an Ordered Range

## Description

Produce an inclusive ordered range tuple and return an empty tuple when the lower bound exceeds the upper.

## Requirements

- Produce an inclusive ordered range tuple and return an empty tuple when the lower bound exceeds the upper.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Recursion depth in type system is one of the limitations of TypeScript, the number is around 45. 

*We need to go deeper*. And we could go deeper.

In this challenge, you are given one lower boundary and one higher boundary, by which a range of natural numbers is inclusively sliced. You should develop a technique that enables you to do recursion deeper than the limitation, since both boundary vary from 0 to 200. 

Note that when `Lower > Higher`, output an empty tuple.

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<InclusiveRange<200, 1>, []>>,
  Expect<Equal<InclusiveRange<10, 5>, []>>,
  Expect<Equal<InclusiveRange<5, 5>, [5]>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00734-extreme-inclusive-range/README.md)
- [Editable source](../../../sources/type-challenges/questions/00734-extreme-inclusive-range/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00734-extreme-inclusive-range/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
