# Check Required Keys

## Description

Check that every requested key is required, including union-key requests.

## Requirements

- Check that every requested key is required, including union-key requests.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement a generic typescript
type A = IsRequiredKey<{ a: number, b?: string },'a'> // true
type B = IsRequiredKey<{ a: number, b?: string },'b'> // false
type C = IsRequiredKey<{ a: number, b?: string },'b' | 'a'> // false
```

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```IsRequiredKey<T, K>```  that return whether ```K``` are required keys of ```T``` .

For example

```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/02857-hard-isrequiredkey/README.md)
- [Editable source](../../../sources/type-challenges/questions/02857-hard-isrequiredkey/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/02857-hard-isrequiredkey/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
