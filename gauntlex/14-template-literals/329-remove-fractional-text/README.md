# Remove Fractional Text

## Description

Remove the fractional part and return a string, including leading-dot and negative-zero cases.

## Requirements

- Remove the fractional part and return a string, including leading-dot and negative-zero cases.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- The expected result is a string, including negative-zero text cases.

### Contract details from the licensed source

Implement the type version of typescript
type A = Trunc<12.34> // 12
```

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

```Math.trunc```, which takes string or number and returns the integer part of a number by removing any fractional digits.

For example:

```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/05140-medium-trunc/README.md)
- [Editable source](../../../sources/type-challenges/questions/05140-medium-trunc/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/05140-medium-trunc/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
