# Capitalize Every Word

## Description

Capitalize words across punctuation boundaries rather than splitting only on spaces.

## Requirements

- Capitalize words across punctuation boundaries rather than splitting only on spaces.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement `CapitalizeWords<T>` which converts the first letter of **each word of a string** to uppercase and leaves the rest as-is.

For example

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

```ts
type capitalized = CapitalizeWords<'hello world, my friends'> // expected to be 'Hello World, My Friends'
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00112-hard-capitalizewords/README.md)
- [Editable source](../../../sources/type-challenges/questions/00112-hard-capitalizewords/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00112-hard-capitalizewords/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
