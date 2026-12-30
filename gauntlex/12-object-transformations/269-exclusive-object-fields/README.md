# Exclusive Object Fields

## Description

Retain keys found in only one of two object types.

## Requirements

- Retain keys found in only one of two object types.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Get an `Object` that is the difference between `O` & `O1`

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<Diff<Foo, Bar>, { gender: number }>>,
  Expect<Equal<Diff<Bar, Foo>, { gender: number }>>,
  Expect<Equal<Diff<Foo, Coo>, { age: string, gender: number }>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00645-medium-diff/README.md)
- [Editable source](../../../sources/type-challenges/questions/00645-medium-diff/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00645-medium-diff/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
