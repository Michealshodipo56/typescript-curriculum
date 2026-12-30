# Fill a Slice

## Description

Fill only the requested nonnegative index interval, respecting defaults and out-of-range boundaries.

## Requirements

- Fill only the requested nonnegative index interval, respecting defaults and out-of-range boundaries.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

`Fill`, a common JavaScript function, now let us implement it with types.
`Fill<T, N, Start?, End?>`, as you can see,`Fill` accepts four types of parameters, of which `T` and `N` are required parameters, and `Start` and `End` are optional parameters.
The requirements for these parameters are: `T` must be a `tuple`, `N` can be any type of value, `Start` and `End` must be integers greater than or equal to 0.


In order to simulate the real function, the test may contain some boundary conditions, I hope you can enjoy it :)

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```ts
type exp = Fill<[1, 2, 3], 0> // expected to be [0, 0, 0]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/04518-medium-fill/README.md)
- [Editable source](../../../sources/type-challenges/questions/04518-medium-fill/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/04518-medium-fill/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
