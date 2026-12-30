# Select a Conditional Type

## Description

Choose between two types from a boolean condition and reject invalid conditions.

## Requirements

- Choose between two types from a boolean condition and reject invalid conditions.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the util type `If<C, T, F>` which accepts condition `C`, a truthy value `T`, and a falsy value `F`. `C` is expected to be either `true` or `false` while `T` and `F` can be any type.

## Tips

- Work out a small input using its exact literal types. Consider constraints before selecting or transforming members.

## Examples

```ts
type A = If<true, 'a', 'b'>  // expected to be 'a'
type B = If<false, 'a', 'b'> // expected to be 'b'
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00268-easy-if/README.md)
- [Editable source](../../../sources/type-challenges/questions/00268-easy-if/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00268-easy-if/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
