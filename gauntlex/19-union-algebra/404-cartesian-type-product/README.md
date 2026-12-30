# Cartesian Type Product

## Description

Generate the Cartesian product of two unions as tuple alternatives.

## Requirements

- Generate the Cartesian product of two unions as tuple alternatives.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Given 2 sets (unions), return its Cartesian product in a set of tuples, e.g.

## Tips

- Consider the empty union and a two-member union first. Distinguish ordered alternatives from the set of union members.

## Examples

```ts
CartesianProduct<1 | 2, 'a' | 'b'> 
// [1, 'a'] | [2, 'a'] | [1, 'b'] | [2, 'b']
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/27862-medium-cartesianproduct/README.md)
- [Editable source](../../../sources/type-challenges/questions/27862-medium-cartesianproduct/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/27862-medium-cartesianproduct/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
