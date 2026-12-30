# Rebuild from Entries

## Description

Rebuild an object from a union of key/value entry tuples.

## Requirements

- Rebuild an object from a union of key/value entry tuples.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the type version of typescript
interface Model {
  name: string;
  age: number;
  locations: string[] | null;
}

type ModelEntries = ['name', string] | ['age', number] | ['locations', string[] | null];

type result = ObjectFromEntries<ModelEntries> // expected to be Model
```

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```Object.fromEntries```

For example:

```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/02949-hard-objectfromentries/README.md)
- [Editable source](../../../sources/type-challenges/questions/02949-hard-objectfromentries/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/02949-hard-objectfromentries/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
