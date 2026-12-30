# Reverse a Tuple

## Description

Reverse tuple positions recursively.

## Requirements

- Reverse tuple positions recursively.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the type version of typescript
type a = Reverse<['a', 'b']> // ['b', 'a']
type b = Reverse<['a', 'b', 'c']> // ['c', 'b', 'a']
```

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```Array.reverse```

For example:

```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/03192-medium-reverse/README.md)
- [Editable source](../../../sources/type-challenges/questions/03192-medium-reverse/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/03192-medium-reverse/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
