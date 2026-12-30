# Tuple Subsequences

## Description

Generate subsequences while preserving the relative order of surviving tuple elements.

## Requirements

- Generate subsequences while preserving the relative order of surviving tuple elements.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Given an array of unique elements, return all possible subsequences.

A subsequence is a sequence that can be derived from an array by deleting some or no elements without changing the order of the remaining elements.

## Tips

- Consider the empty union and a two-member union first. Distinguish ordered alternatives from the set of union members.

## Examples

```typescript
type A = Subsequence<[1, 2]> // [] | [1] | [2] | [1, 2]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/08987-medium-subsequence/README.md)
- [Editable source](../../../sources/type-challenges/questions/08987-medium-subsequence/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/08987-medium-subsequence/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
