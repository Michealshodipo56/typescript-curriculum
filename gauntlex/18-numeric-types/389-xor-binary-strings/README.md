# XOR Binary Strings

## Description

XOR binary strings, aligning unequal lengths as required by the tests.

## Requirements

- XOR binary strings, aligning unequal lengths as required by the tests.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement typescript
BitwiseXOR<'0','1'> // expect '1'
BitwiseXOR<'1','1'> // expect '0'
BitwiseXOR<'10','1'>  // expect '11'
```

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

```BitwiseXOR<S1,S2>``` which takes two binary string literal type and returns a binary string that represents the bitwise XOR of S1 and S2

For example:

```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/30575-hard-bitwisexor/README.md)
- [Editable source](../../../sources/type-challenges/questions/30575-hard-bitwisexor/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/30575-hard-bitwisexor/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
