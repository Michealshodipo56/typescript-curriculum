# Selectively Optional Fields

## Description

Make selected properties optional and default to all properties.

## Requirements

- Make selected properties optional and default to all properties.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement a generic `PartialByKeys<T, K>` which takes two type argument `T` and `K`.

`K` specify the set of properties of `T` that should set to be optional. When `K` is not provided, it should make all properties optional just like the normal `Partial<T>`.

For example

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```typescript
interface User {
  name: string
  age: number
  address: string
}

type UserPartialName = PartialByKeys<User, 'name'> // { name?:string; age:number; address:string }
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/02757-medium-partialbykeys/README.md)
- [Editable source](../../../sources/type-challenges/questions/02757-medium-partialbykeys/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/02757-medium-partialbykeys/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
