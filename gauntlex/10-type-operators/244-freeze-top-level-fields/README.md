# Freeze Top-Level Fields

## Description

Make every top-level property readonly while preserving its value type.

## Requirements

- Make every top-level property readonly while preserving its value type.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the built-in `Readonly<T>` generic without using it.

Constructs a type with all properties of T set to readonly, meaning the properties of the constructed type cannot be reassigned.

## Tips

- Work out a small input using its exact literal types. Consider constraints before selecting or transforming members.

## Examples

```ts
interface Todo {
  title: string
  description: string
}

const todo: MyReadonly<Todo> = {
  title: "Hey",
  description: "foobar"
}

todo.title = "Hello" // Error: cannot reassign a readonly property
todo.description = "barFoo" // Error: cannot reassign a readonly property
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00007-easy-readonly/README.md)
- [Editable source](../../../sources/type-challenges/questions/00007-easy-readonly/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00007-easy-readonly/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
