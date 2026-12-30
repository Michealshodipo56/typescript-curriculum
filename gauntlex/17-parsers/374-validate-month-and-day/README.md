# Validate Month and Day

## Description

Validate a four-character month/day value without leap-year support.

## Requirements

- Validate a four-character month/day value without leap-year support.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement a type `ValidDate`, which takes an input type T and returns whether T is a valid date.

**Leap year is not considered**

Good Luck!

## Tips

- Write out a small accepted input and an invalid input, showing each token boundary. Identify how to stop recursion on empty input.

## Examples

```ts
ValidDate<'0102'> // true
ValidDate<'0131'> // true
ValidDate<'1231'> // true
ValidDate<'0229'> // false
ValidDate<'0100'> // false
ValidDate<'0132'> // false
ValidDate<'1301'> // false
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/09155-hard-validdate/README.md)
- [Editable source](../../../sources/type-challenges/questions/09155-hard-validdate/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/09155-hard-validdate/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
