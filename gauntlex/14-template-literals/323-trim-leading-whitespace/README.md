# Trim Leading Whitespace

## Description

Trim leading spaces, tabs, and newlines.

## Requirements

- Trim leading spaces, tabs, and newlines.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement `TrimLeft<T>` which takes an exact string type and returns a new string with the whitespace beginning removed.

For example

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

```ts
type trimmed = TrimLeft<'  Hello World  '> // expected to be 'Hello World  '
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00106-medium-trimleft/README.md)
- [Editable source](../../../sources/type-challenges/questions/00106-medium-trimleft/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00106-medium-trimleft/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
