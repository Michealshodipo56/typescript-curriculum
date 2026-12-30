# Keep Optional Fields

## Description

Keep optional properties without losing their optional modifier.

## Requirements

- Keep optional properties without losing their optional modifier.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the advanced util type `GetOptional<T>`, which remains all the optional fields

For example

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```ts
type I = GetOptional<{ foo: number, bar?: string }> // expected to be { bar?: string }
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00059-hard-get-optional/README.md)
- [Editable source](../../../sources/type-challenges/questions/00059-hard-get-optional/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00059-hard-get-optional/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
