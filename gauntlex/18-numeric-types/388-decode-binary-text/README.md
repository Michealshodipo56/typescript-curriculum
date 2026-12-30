# Decode Binary Text

## Description

Convert a nonempty binary string of at most eight bits into a numeric literal.

## Requirements

- Convert a nonempty binary string of at most eight bits into a numeric literal.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement `BinaryToDecimal<S>` which takes an exact string type `S` consisting 0 and 1 and returns an exact number type corresponding with `S` when `S` is regarded as a binary.
You can assume that the length of `S` is equal to or less than 8 and `S` is not empty.

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

```ts
type Res1 = BinaryToDecimal<'10'>; // expected to be 2
type Res2 = BinaryToDecimal<'0011'>; // expected to be 3
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/06141-hard-binary-to-decimal/README.md)
- [Editable source](../../../sources/type-challenges/questions/06141-hard-binary-to-decimal/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/06141-hard-binary-to-decimal/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
