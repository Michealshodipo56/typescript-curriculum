# Distinct Tuple Items

## Description

Deduplicate while preserving order and distinctions among any, unknown, never, and literals.

## Requirements

- Deduplicate while preserving order and distinctions among any, unknown, never, and literals.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Uniqueness must use the tested strict equality for any, unknown and never.

### Contract details from the licensed source

Implement the type version of Lodash.uniq, Unique<T> takes an Array T, returns the Array T without repeated values.

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```ts
type Res = Unique<[1, 1, 2, 2, 3, 3]>; // expected to be [1, 2, 3]
type Res1 = Unique<[1, 2, 3, 4, 4, 5, 6, 7]>; // expected to be [1, 2, 3, 4, 5, 6, 7]
type Res2 = Unique<[1, "a", 2, "b", 2, "a"]>; // expected to be [1, "a", 2, "b"]
type Res3 = Unique<[string, number, 1, "a", 1, string, 2, "b", 2, number]>; // expected to be [string, number, 1, "a", 2, "b"]
type Res4 = Unique<[unknown, unknown, any, any, never, never]>; // expected to be [unknown, any, never]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/05360-medium-unique/README.md)
- [Editable source](../../../sources/type-challenges/questions/05360-medium-unique/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/05360-medium-unique/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
