# Extend an Object Shape

## Description

Add one named property with the supplied value type.

## Requirements

- Add one named property with the supplied value type.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement a type that adds a new field to the interface. The type takes the three arguments. The output should be an object with the new field.

For example

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```ts
type Test = { id: '1' }
type Result = AppendToObject<Test, 'value', 4> // expected to be { id: '1', value: 4 }
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00527-medium-append-to-object/README.md)
- [Editable source](../../../sources/type-challenges/questions/00527-medium-append-to-object/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00527-medium-append-to-object/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
