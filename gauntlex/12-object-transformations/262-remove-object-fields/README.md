# Remove Object Fields

## Description

Remove selected keys while preserving remaining property modifiers.

## Requirements

- Remove selected keys while preserving remaining property modifiers.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the built-in `Omit<T, K>` generic without using it.

Constructs a type by picking all properties from `T` and then removing `K`

For example

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```ts
interface Todo {
  title: string
  description: string
  completed: boolean
}

type TodoPreview = MyOmit<Todo, 'description' | 'title'>

const todo: TodoPreview = {
  completed: false,
}
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00003-medium-omit/README.md)
- [Editable source](../../../sources/type-challenges/questions/00003-medium-omit/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00003-medium-omit/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
