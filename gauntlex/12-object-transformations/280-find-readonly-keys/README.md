# Find Readonly Keys

## Description

Produce a union of readonly keys; compare with the preceding mutable-key task.

## Requirements

- Produce a union of readonly keys; compare with the preceding mutable-key task.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Needs modifier-sensitive equality; ordinary assignability cannot reliably identify readonly keys.

### Contract details from the licensed source

Implement a generic `GetReadonlyKeys<T>` that returns a union of the readonly keys of an Object.

For example

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```ts
interface Todo {
  readonly title: string
  readonly description: string
  completed: boolean
}

type Keys = GetReadonlyKeys<Todo> // expected to be "title" | "description"
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00005-extreme-readonly-keys/README.md)
- [Editable source](../../../sources/type-challenges/questions/00005-extreme-readonly-keys/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00005-extreme-readonly-keys/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
