# Remove First Item

## Description

Remove the first element and reject non-array input.

## Requirements

- Remove the first element and reject non-array input.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the type version of typescript
type Result = Shift<[3, 2, 1]> // [2, 1]
```

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```Array.shift```

For example

```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/03062-medium-shift/README.md)
- [Editable source](../../../sources/type-challenges/questions/03062-medium-shift/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/03062-medium-shift/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
