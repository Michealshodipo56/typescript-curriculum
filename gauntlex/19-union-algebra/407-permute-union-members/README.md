# Permute Union Members

## Description

Generate tuple permutations from union members, handling never as the empty case.

## Requirements

- Generate tuple permutations from union members, handling never as the empty case.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement permutation type that transforms union types into the array that includes permutations of unions.

## Tips

- Consider the empty union and a two-member union first. Distinguish ordered alternatives from the set of union members.

## Examples

```typescript
type perm = Permutation<'A' | 'B' | 'C'>; // ['A', 'B', 'C'] | ['A', 'C', 'B'] | ['B', 'A', 'C'] | ['B', 'C', 'A'] | ['C', 'A', 'B'] | ['C', 'B', 'A']
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00296-medium-permutation/README.md)
- [Editable source](../../../sources/type-challenges/questions/00296-medium-permutation/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00296-medium-permutation/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
