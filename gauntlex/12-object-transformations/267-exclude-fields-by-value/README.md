# Exclude Fields by Value

## Description

Remove properties whose values are assignable to a requested type.

## Requirements

- Remove properties whose values are assignable to a requested type.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

From typescript
type OmitBoolean = OmitByType<{
  name: string
  count: number
  isReadonly: boolean
  isEnable: boolean
}, boolean> // { name: string; count: number }
```

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```T```, pick a set of properties whose type are not assignable to ```U```.

For Example

```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/02852-medium-omitbytype/README.md)
- [Editable source](../../../sources/type-challenges/questions/02852-medium-omitbytype/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/02852-medium-omitbytype/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
