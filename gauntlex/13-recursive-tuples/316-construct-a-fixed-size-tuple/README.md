# Construct a Fixed-Size Tuple

## Description

Construct a tuple of a requested length and observe the supplied compiler-depth boundary case.

## Requirements

- Construct a tuple of a requested length and observe the supplied compiler-depth boundary case.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- 999 elements are tested; a 1000-element invocation deliberately expects a compiler-depth error in the source environment.

### Contract details from the licensed source

Construct a tuple with a given length.

For example

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```ts
type result = ConstructTuple<2> // expect to be [unknown, unknown]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/07544-medium-construct-tuple/README.md)
- [Editable source](../../../sources/type-challenges/questions/07544-medium-construct-tuple/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/07544-medium-construct-tuple/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
