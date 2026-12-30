# Mirror Text Predicate

## Description

Check whether a string or numeric literal reads the same forward and backward.

## Requirements

- Check whether a string or numeric literal reads the same forward and backward.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement type typescript
IsPalindrome<'abc'> // false
IsPalindrome<121> // true
```

## Tips

- Write out a small accepted input and an invalid input, showing each token boundary. Identify how to stop recursion on empty input.

## Examples

```IsPalindrome<T>``` to check whether  a string or number is palindrome.

For example:

```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/04037-hard-ispalindrome/README.md)
- [Editable source](../../../sources/type-challenges/questions/04037-hard-ispalindrome/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/04037-hard-ispalindrome/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
