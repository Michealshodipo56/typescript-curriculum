# Build Nested Keys

## Description

Build a nested object from a tuple of property names and a terminal value type.

## Requirements

- Build a nested object from a tuple of property names and a terminal value type.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Given a tuple type typescript
type a = TupleToNestedObject<['a'], string> // {a: string}
type b = TupleToNestedObject<['a', 'b'], number> // {a: {b: number}}
type c = TupleToNestedObject<[], boolean> // boolean. if the tuple is empty, just return the U type
```

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```T``` that only contains string type, and a type ```U```, build an object recursively.

```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/03188-medium-tuple-to-nested-object/README.md)
- [Editable source](../../../sources/type-challenges/questions/03188-medium-tuple-to-nested-object/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/03188-medium-tuple-to-nested-object/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
