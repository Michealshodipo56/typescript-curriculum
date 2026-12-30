# Check a Suffix

## Description

Test a string suffix, including the empty-suffix case.

## Requirements

- Test a string suffix, including the empty-suffix case.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement `EndsWith<T, U>` which takes two exact string types and returns whether `T` ends with `U`

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

```typescript
type a = EndsWith<'abc', 'bc'> // expected to be true
type b = EndsWith<'abc', 'abc'> // expected to be true
type c = EndsWith<'abc', 'd'> // expected to be false
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/02693-medium-endswith/README.md)
- [Editable source](../../../sources/type-challenges/questions/02693-medium-endswith/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/02693-medium-endswith/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
