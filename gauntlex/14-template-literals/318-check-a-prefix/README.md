# Check a Prefix

## Description

Test a string prefix, including the empty-prefix case.

## Requirements

- Test a string prefix, including the empty-prefix case.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement `StartsWith<T, U>` which takes two exact string types and returns whether `T` starts with `U`

For example

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

```typescript
type a = StartsWith<'abc', 'ac'> // expected to be false
type b = StartsWith<'abc', 'ab'> // expected to be true
type c = StartsWith<'abc', 'abcd'> // expected to be false
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/02688-medium-startswith/README.md)
- [Editable source](../../../sources/type-challenges/questions/02688-medium-startswith/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/02688-medium-startswith/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
