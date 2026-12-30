# Merge with Precedence

## Description

Merge objects with the second object's property types winning collisions.

## Requirements

- Merge objects with the second object's property types winning collisions.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Merge two types into a new type. Keys of the second type overrides keys of the first type.

For example

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```ts
type foo = {
  name: string
  age: string
}
type coo = {
  age: number
  sex: string
}

type Result = Merge<foo, coo> // expected to be {name: string, age: number, sex: string}
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00599-medium-merge/README.md)
- [Editable source](../../../sources/type-challenges/questions/00599-medium-merge/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00599-medium-merge/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
