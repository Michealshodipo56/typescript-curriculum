# Public Object Fields

## Description

Remove underscore-prefixed keys while preserving modifiers on public members.

## Requirements

- Remove underscore-prefixed keys while preserving modifiers on public members.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Remove the key starting with `_` from given type `T`.

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<PublicType<{ a: number }>, { a: number }>>,
  Expect<Equal<PublicType<{ _b: string | bigint }>, {}>>,
  Expect<Equal<PublicType<{ readonly c?: number }>, { readonly c?: number }>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/28333-medium-public-type/README.md)
- [Editable source](../../../sources/type-challenges/questions/28333-medium-public-type/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/28333-medium-public-type/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
