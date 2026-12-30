# Recognize Negative Literals

## Description

Detect a negative numeric literal and reject broad number or union inputs with never.

## Requirements

- Detect a negative numeric literal and reject broad number or union inputs with never.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Reject broad number and numeric unions; union detection is a prerequisite.

### Contract details from the licensed source

Sometimes when working with numeric literals, we need to rule out (or enforce) that the provided number is a positive integer.

To do that, we first need a way to tell if the number is negative.

Write a type-level function `IsNegativeNumber` that accepts a number `N` and returns:

- `true` if `N` is negative
- `false` if `N` is positive
- `false` if `N` is `0`, 
- `never` if `N` is `number`
- `never` if `N` is a union

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<IsNegativeNumber<0>, false>>,
  Expect<Equal<IsNegativeNumber<number>, never>>,
  Expect<Equal<IsNegativeNumber<-1 | -2>, never>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/25747-hard-isnegativenumber/README.md)
- [Editable source](../../../sources/type-challenges/questions/25747-hard-isnegativenumber/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/25747-hard-isnegativenumber/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
