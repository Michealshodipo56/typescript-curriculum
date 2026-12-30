# Append a Tuple Item

## Description

Append a new element to a tuple without widening the existing positions.

## Requirements

- Append a new element to a tuple without widening the existing positions.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the generic version of typescript
type Result = Push<[1, 2], '3'> // [1, 2, '3']
```

## Tips

- Work out a small input using its exact literal types. Consider constraints before selecting or transforming members.

## Examples

```Array.push```

For example:

```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/03057-easy-push/README.md)
- [Editable source](../../../sources/type-challenges/questions/03057-easy-push/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/03057-easy-push/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
