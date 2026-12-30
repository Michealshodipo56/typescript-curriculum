# Square a Literal

## Description

Square positive and negative literals while accounting for tuple-size growth.

## Requirements

- Square positive and negative literals while accounting for tuple-size growth.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Given a number, your type should return its square.

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<Square<0>, 0>>,
  Expect<Equal<Square<1>, 1>>,
  Expect<Equal<Square<3>, 9>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/27133-medium-square/README.md)
- [Editable source](../../../sources/type-challenges/questions/27133-medium-square/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/27133-medium-square/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
