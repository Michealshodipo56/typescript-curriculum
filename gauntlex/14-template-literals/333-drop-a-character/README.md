# Drop a Character

## Description

Remove occurrences of a specified character and retain the negative test for an empty removal string.

## Requirements

- Remove occurrences of a specified character and retain the negative test for an empty removal string.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Drop a specified char from a string.

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

```ts
type Butterfly = DropChar<' b u t t e r f l y ! ', ' '> // 'butterfly!'
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/02070-medium-drop-char/README.md)
- [Editable source](../../../sources/type-challenges/questions/02070-medium-drop-char/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/02070-medium-drop-char/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
