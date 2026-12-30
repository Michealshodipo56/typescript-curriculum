# Lift Nested Fields

## Description

Lift a selected object-valued property's fields into the containing object and reject an invalid selection.

## Requirements

- Lift a selected object-valued property's fields into the containing object and reject an invalid selection.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement a type that extract prop value to the interface. The type takes the two arguments. The output should be an object with the prop values.
  Prop value is object.

  For example

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```ts
type Test = { id: '1', myProp: { foo: '2' }}
type Result = ExtractToObject<Test, 'myProp'> // expected to be { id: '1', foo: '2' }
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/29650-medium-extracttoobject/README.md)
- [Editable source](../../../sources/type-challenges/questions/29650-medium-extracttoobject/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/29650-medium-extracttoobject/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
