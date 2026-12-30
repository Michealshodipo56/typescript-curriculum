# Locate First Match

## Description

Find the first exact match and return its index or -1.

## Requirements

- Find the first exact match and return its index or -1.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the type version of Array.indexOf, indexOf<T, U> takes an Array T, any U and returns the index of the first U in Array T.

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```ts
type Res = IndexOf<[1, 2, 3], 2>; // expected to be 1
type Res1 = IndexOf<[2,6, 3,8,4,1,7, 3,9], 3>; // expected to be 2
type Res2 = IndexOf<[0, 0, 0], 2>; // expected to be -1
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/05153-medium-indexof/README.md)
- [Editable source](../../../sources/type-challenges/questions/05153-medium-indexof/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/05153-medium-indexof/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
