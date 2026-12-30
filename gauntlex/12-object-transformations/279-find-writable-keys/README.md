# Find Writable Keys

## Description

Produce a union of mutable keys using modifier-sensitive comparison.

## Requirements

- Produce a union of mutable keys using modifier-sensitive comparison.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the advanced util type MutableKeys<T>, which picks all the mutable (not readonly) keys into a union.

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```ts
type Keys = MutableKeys<{ readonly foo: string; bar: number }>;
// expected to be “bar”
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/05181-hard-mutable-keys/README.md)
- [Editable source](../../../sources/type-challenges/questions/05181-hard-mutable-keys/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/05181-hard-mutable-keys/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
