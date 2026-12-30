# Prepend a Tuple Item

## Description

Prepend a new element to a tuple.

## Requirements

- Prepend a new element to a tuple.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the type version of typescript
type Result = Unshift<[1, 2], 0> // [0, 1, 2]
```

## Tips

- Work out a small input using its exact literal types. Consider constraints before selecting or transforming members.

## Examples

```Array.unshift```

For example:

```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/03060-easy-unshift/README.md)
- [Editable source](../../../sources/type-challenges/questions/03060-easy-unshift/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/03060-easy-unshift/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
