# Trim Outer Whitespace

## Description

Trim both ends while retaining internal whitespace.

## Requirements

- Trim both ends while retaining internal whitespace.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement `Trim<T>` which takes an exact string type and returns a new string with the whitespace from both ends removed.

For example

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

```ts
type trimmed = Trim<'  Hello World  '> // expected to be 'Hello World'
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00108-medium-trim/README.md)
- [Editable source](../../../sources/type-challenges/questions/00108-medium-trim/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00108-medium-trim/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
