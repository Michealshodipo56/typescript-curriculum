# Split Literal Text

## Description

Split literal strings by a separator, including omitted/empty separators and broad string input.

## Requirements

- Split literal strings by a separator, including omitted/empty separators and broad string input.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

The well known `split()` method splits a string into an array of substrings by looking for a separator, and returns the new array. The goal of this challenge is to split a string, by using a separator, but in the type system!

## Tips

- Write out a small accepted input and an invalid input, showing each token boundary. Identify how to stop recursion on empty input.

## Examples

```ts
type result = Split<'Hi! How are you?', ' '>  // should be ['Hi!', 'How', 'are', 'you?']
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/02822-hard-split/README.md)
- [Editable source](../../../sources/type-challenges/questions/02822-hard-split/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/02822-hard-split/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
