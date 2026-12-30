# Make Fields Writable

## Description

Remove readonly from objects and tuples while rejecting primitive inputs.

## Requirements

- Remove readonly from objects and tuples while rejecting primitive inputs.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the generic typescript
interface Todo {
  readonly title: string
  readonly description: string
  readonly completed: boolean
}

type MutableTodo = Mutable<Todo> // { title: string; description: string; completed: boolean; }

```

## Tips

- Work out a small input using its exact literal types. Consider constraints before selecting or transforming members.

## Examples

```Mutable<T>``` which makes all properties in ```T``` mutable (not readonly).

For example

```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/02793-medium-mutable/README.md)
- [Editable source](../../../sources/type-challenges/questions/02793-medium-mutable/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/02793-medium-mutable/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
