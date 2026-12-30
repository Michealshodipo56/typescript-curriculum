# Replace All Substrings

## Description

Replace every substring occurrence without looping indefinitely on an empty pattern.

## Requirements

- Replace every substring occurrence without looping indefinitely on an empty pattern.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement `ReplaceAll<S, From, To>` which replace the all the substring `From` with `To` in the given string `S`

For example

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

```ts
type replaced = ReplaceAll<'t y p e s', ' ', ''> // expected to be 'types'
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00119-medium-replaceall/README.md)
- [Editable source](../../../sources/type-challenges/questions/00119-medium-replaceall/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00119-medium-replaceall/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
