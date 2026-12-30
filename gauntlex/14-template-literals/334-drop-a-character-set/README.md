# Drop a Character Set

## Description

Remove a set of characters from a string regardless of the order in the removal set.

## Requirements

- Remove a set of characters from a string regardless of the order in the removal set.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Drop the specified chars from a string.

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

```ts
type Butterfly = DropString<'foobar!', 'fb'> // 'ooar!'
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/02059-hard-drop-string/README.md)
- [Editable source](../../../sources/type-challenges/questions/02059-hard-drop-string/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/02059-hard-drop-string/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
