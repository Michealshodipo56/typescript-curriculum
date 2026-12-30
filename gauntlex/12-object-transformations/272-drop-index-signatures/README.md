# Drop Index Signatures

## Description

Remove broad string, number, and symbol index signatures while retaining named members.

## Requirements

- Remove broad string, number, and symbol index signatures while retaining named members.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement `RemoveIndexSignature<T>` , exclude the index signature from object types.

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```ts
type Foo = {
  [key: string]: any
  foo(): void
}

type A = RemoveIndexSignature<Foo> // expected { foo(): void }
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/01367-medium-remove-index-signature/README.md)
- [Editable source](../../../sources/type-challenges/questions/01367-medium-remove-index-signature/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/01367-medium-remove-index-signature/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
