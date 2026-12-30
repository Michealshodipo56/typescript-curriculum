# Find a Tagged Member

## Description

Select a discriminated-union member by its type field.

## Requirements

- Select a discriminated-union member by its type field.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Sometimes, you may want to look up a type in a union by its attributes.

In this challenge, we would like to get the corresponding type by searching for the common `type` field in the union `Cat | Dog`. In other words, we will expect to get `Dog` for `LookUp<Dog | Cat, 'dog'>` and `Cat` for `LookUp<Dog | Cat, 'cat'>` in the following example.

## Tips

- Work out a small input using its exact literal types. Consider constraints before selecting or transforming members.

## Examples

```ts
interface Cat {
  type: 'cat'
  breeds: 'Abyssinian' | 'Shorthair' | 'Curl' | 'Bengal'
}

interface Dog {
  type: 'dog'
  breeds: 'Hound' | 'Brittany' | 'Bulldog' | 'Boxer'
  color: 'brown' | 'white' | 'black'
}

type MyDogType = LookUp<Cat | Dog, 'dog'> // expected to be `Dog`
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00062-medium-type-lookup/README.md)
- [Editable source](../../../sources/type-challenges/questions/00062-medium-type-lookup/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00062-medium-type-lookup/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
