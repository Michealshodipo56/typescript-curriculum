# Capitalize Initial

## Description

Capitalize only the first character while preserving the remainder.

## Requirements

- Capitalize only the first character while preserving the remainder.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement `Capitalize<T>` which converts the first letter of a string to uppercase and leave the rest as-is.

For example

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

```ts
type capitalized = Capitalize<'hello world'> // expected to be 'Hello world'
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00110-medium-capitalize/README.md)
- [Editable source](../../../sources/type-challenges/questions/00110-medium-capitalize/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00110-medium-capitalize/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
