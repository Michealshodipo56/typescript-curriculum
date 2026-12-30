# Compare Signed Integers

## Description

Compare signed numeric literals with the supplied comparison enum; note the extra decimal tests.

## Requirements

- Compare signed numeric literals with the supplied comparison enum; note the extra decimal tests.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Decimal cases are compiled tests even though presented as extra work; includes large magnitudes.

### Contract details from the licensed source

Implement a type-level integers comparator. We've provided an enum for indicating the comparison result, like this:

- If `a` is greater than `b`, type should be `Comparison.Greater`.
- If `a` and `b` are equal, type should be `Comparison.Equal`.
- If `a` is lower than `b`, type should be `Comparison.Lower`.

**Note that `a` and `b` can be positive integers or negative integers or zero, even one is positive while another one is negative.**

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<Comparator<5, 5>, Comparison.Equal>>,
  Expect<Equal<Comparator<5, 6>, Comparison.Lower>>,
  Expect<Equal<Comparator<5, 8>, Comparison.Lower>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00274-extreme-integers-comparator/README.md)
- [Editable source](../../../sources/type-challenges/questions/00274-extreme-integers-comparator/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00274-extreme-integers-comparator/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
