# Recognize Odd Literals

## Description

Detect odd numeric literals while handling fractional, scientific-notation, and broad-number cases.

## Requirements

- Detect odd numeric literals while handling fractional, scientific-notation, and broad-number cases.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Broad numbers, decimals and exponent-format edge cases are included.

### Contract details from the licensed source

return true is a number is odd

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<IsOdd<5>, true>>,
  Expect<Equal<IsOdd<2023>, true>>,
  Expect<Equal<IsOdd<1453>, true>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/30301-medium-isodd/README.md)
- [Editable source](../../../sources/type-challenges/questions/30301-medium-isodd/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/30301-medium-isodd/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
