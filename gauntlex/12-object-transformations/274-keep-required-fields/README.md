# Keep Required Fields

## Description

Keep required properties, distinguishing required undefined from optional undefined.

## Requirements

- Keep required properties, distinguishing required undefined from optional undefined.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the advanced util type `GetRequired<T>`, which remains all the required fields

For example

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```ts
type I = GetRequired<{ foo: number, bar?: string }> // expected to be { foo: number }
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00057-hard-get-required/README.md)
- [Editable source](../../../sources/type-challenges/questions/00057-hard-get-required/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00057-hard-get-required/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
