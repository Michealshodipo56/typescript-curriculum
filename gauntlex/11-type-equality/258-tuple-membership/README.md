# Tuple Membership

## Description

Check tuple membership by exact type identity, not mere assignability.

## Requirements

- Check tuple membership by exact type identity, not mere assignability.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Strict equality distinguishes broad and literal types, readonly shapes, unions and special types.

### Contract details from the licensed source

Implement the JavaScript `Array.includes` function in the type system. A type takes the two arguments. The output should be a boolean `true` or `false`.

## Tips

- Compare ordinary types with never, any and unknown. Check whether a conditional type distributes over a union or compares the union as a whole.

## Examples

```ts
type isPillarMen = Includes<['Kars', 'Esidisi', 'Wamuu', 'Santana'], 'Dio'> // expected to be `false`
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00898-easy-includes/README.md)
- [Editable source](../../../sources/type-challenges/questions/00898-easy-includes/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00898-easy-includes/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
