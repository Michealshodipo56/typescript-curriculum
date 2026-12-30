# Select Object Fields

## Description

Select specified object keys and reject invalid key selections.

## Requirements

- Select specified object keys and reject invalid key selections.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the built-in `Pick<T, K>` generic without using it.

Constructs a type by picking the set of properties `K` from `T`

## Tips

- Work out a small input using its exact literal types. Consider constraints before selecting or transforming members.

## Examples

```ts
interface Todo {
  title: string
  description: string
  completed: boolean
}

type TodoPreview = MyPick<Todo, 'title' | 'completed'>

const todo: TodoPreview = {
    title: 'Clean room',
    completed: false,
}
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00004-easy-pick/README.md)
- [Editable source](../../../sources/type-challenges/questions/00004-easy-pick/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00004-easy-pick/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
