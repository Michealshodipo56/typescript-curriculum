# Remove Union Members

## Description

Remove assignable members from a union with a distributive conditional.

## Requirements

- Remove assignable members from a union with a distributive conditional.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the built-in `Exclude<T, U>`

> Exclude from `T` those types that are assignable to `U`

## Tips

- Work out a small input using its exact literal types. Consider constraints before selecting or transforming members.

## Examples

```ts
type Result = MyExclude<'a' | 'b' | 'c', 'a'> // 'b' | 'c'
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00043-easy-exclude/README.md)
- [Editable source](../../../sources/type-challenges/questions/00043-easy-exclude/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00043-easy-exclude/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
