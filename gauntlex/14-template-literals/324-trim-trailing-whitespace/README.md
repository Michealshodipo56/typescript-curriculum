# Trim Trailing Whitespace

## Description

Trim trailing spaces, tabs, and newlines.

## Requirements

- Trim trailing spaces, tabs, and newlines.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement `TrimRight<T>` which takes an exact string type and returns a new string with the whitespace ending removed.

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

```ts
type Trimmed = TrimRight<'   Hello World    '> // expected to be '   Hello World'
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/04803-medium-trim-right/README.md)
- [Editable source](../../../sources/type-challenges/questions/04803-medium-trim-right/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/04803-medium-trim-right/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
