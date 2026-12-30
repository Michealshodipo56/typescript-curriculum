# Replace First Substring

## Description

Replace the first substring occurrence and handle an empty search string safely.

## Requirements

- Replace the first substring occurrence and handle an empty search string safely.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement `Replace<S, From, To>` which replace the string `From` with `To` once in the given string `S`

For example

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

```ts
type replaced = Replace<'types are fun!', 'fun', 'awesome'> // expected to be 'types are awesome!'
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00116-medium-replace/README.md)
- [Editable source](../../../sources/type-challenges/questions/00116-medium-replace/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00116-medium-replace/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
