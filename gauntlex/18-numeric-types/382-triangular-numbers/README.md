# Triangular Numbers

## Description

Compute triangular numbers by accumulating the sequence from zero to N.

## Requirements

- Compute triangular numbers by accumulating the sequence from zero to N.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Given a number N, find the Nth triangular number, i.e. `1 + 2 + 3 + ... + N`

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<Triangular<0>, 0>>,
  Expect<Equal<Triangular<1>, 1>>,
  Expect<Equal<Triangular<3>, 6>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/27152-medium-triangular-number/README.md)
- [Editable source](../../../sources/type-challenges/questions/27152-medium-triangular-number/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/27152-medium-triangular-number/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
