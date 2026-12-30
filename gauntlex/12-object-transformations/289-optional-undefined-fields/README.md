# Optional Undefined Fields

## Description

Make undefined-capable properties optional, optionally restricting the affected key set.

## Requirements

- Make undefined-capable properties optional, optionally restricting the affected key set.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the util type `OptionalUndefined<T, Props>` that turns all the properties of `T` that can be `undefined`, into optional properties. In addition, a second -optional- generic `Props` can be passed to restrict the properties that can be altered.

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```ts
OptionalUndefined<{ value: string | undefined, description: string }>
// { value?: string | undefined; description: string }

OptionalUndefined<{ value: string | undefined, description: string | undefined, author: string | undefined }, 'description' | 'author'>
// { value: string | undefined; description?: string | undefined, author?: string | undefined }
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/28143-hard-optionalundefined/README.md)
- [Editable source](../../../sources/type-challenges/questions/28143-hard-optionalundefined/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/28143-hard-optionalundefined/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
