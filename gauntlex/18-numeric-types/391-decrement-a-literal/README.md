# Decrement a Literal

## Description

Decrement a positive integer, including the large decimal literal in the supplied tests.

## Requirements

- Decrement a positive integer, including the large decimal literal in the supplied tests.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Given a number (always positive) as a type. Your type should return the number decreased by one.

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

```ts
type Zero = MinusOne<1> // 0
type FiftyFour = MinusOne<55> // 54
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/02257-medium-minusone/README.md)
- [Editable source](../../../sources/type-challenges/questions/02257-medium-minusone/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/02257-medium-minusone/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
