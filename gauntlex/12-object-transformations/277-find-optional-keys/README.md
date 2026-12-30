# Find Optional Keys

## Description

Produce a union of optional keys.

## Requirements

- Produce a union of optional keys.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the advanced util type `OptionalKeys<T>`, which picks all the optional keys into a union.

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<OptionalKeys<{ a: number, b?: string }>, 'b'>>,
  Expect<Equal<OptionalKeys<{ a: undefined, b?: undefined }>, 'b'>>,
  Expect<Equal<OptionalKeys<{ a: undefined, b?: undefined, c?: string, d?: null }>, 'b' | 'c' | 'd'>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00090-hard-optional-keys/README.md)
- [Editable source](../../../sources/type-challenges/questions/00090-hard-optional-keys/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00090-hard-optional-keys/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
