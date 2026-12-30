# Object Entry Union

## Description

Turn object properties into entry tuples, including optional-property undefined in this snapshot's tests.

## Requirements

- Turn object properties into entry tuples, including optional-property undefined in this snapshot's tests.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Pinned expectations retain undefined for optional entries; do not substitute a different snapshot contract.

### Contract details from the licensed source

Implement the type version of typescript
interface Model {
  name: string;
  age: number;
  locations: string[] | null;
}
type modelEntries = ObjectEntries<Model> // ['name', string] | ['age', number] | ['locations', string[] | null];
```

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```Object.entries```

For example 

```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/02946-medium-objectentries/README.md)
- [Editable source](../../../sources/type-challenges/questions/02946-medium-objectentries/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/02946-medium-objectentries/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
