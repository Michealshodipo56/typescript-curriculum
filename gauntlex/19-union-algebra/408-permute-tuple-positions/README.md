# Permute Tuple Positions

## Description

Generate tuple permutations without collapsing overlapping or special element types into a union first.

## Requirements

- Generate tuple permutations without collapsing overlapping or special element types into a union first.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Retain absorbing any/unknown/never tuple entries rather than collapsing them through a union.

### Contract details from the licensed source

Given a generic tuple type `T extends unknown[]`, write a type which produces all permutations of `T` as a union.

## Tips

- Consider the empty union and a two-member union first. Distinguish ordered alternatives from the set of union members.

## Examples

```ts
PermutationsOfTuple<[1, number, unknown]>
// Should return:
// | [1, number, unknown]
// | [1, unknown, number]
// | [number, 1, unknown]
// | [unknown, 1, number]
// | [number, unknown, 1]
// | [unknown, number ,1]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/21220-medium-permutations-of-tuple/README.md)
- [Editable source](../../../sources/type-challenges/questions/21220-medium-permutations-of-tuple/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/21220-medium-permutations-of-tuple/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
