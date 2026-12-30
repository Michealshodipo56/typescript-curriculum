# Generate Character Combinations

## Description

Generate all strings that use each source character at most once, including the empty result.

## Requirements

- Generate all strings that use each source character at most once, including the empty result.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement type ts
type AllCombinations_ABC = AllCombinations<'ABC'>;
// should be '' | 'A' | 'B' | 'C' | 'AB' | 'AC' | 'BA' | 'BC' | 'CA' | 'CB' | 'ABC' | 'ACB' | 'BAC' | 'BCA' | 'CAB' | 'CBA'
```

## Tips

- Consider the empty union and a two-member union first. Distinguish ordered alternatives from the set of union members.

## Examples

```AllCombinations<S>``` that return all combinations of strings which use characters from ```S``` at most once.

For example:

```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/04260-medium-nomiwase/README.md)
- [Editable source](../../../sources/type-challenges/questions/04260-medium-nomiwase/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/04260-medium-nomiwase/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
