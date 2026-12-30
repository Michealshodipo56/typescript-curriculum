# Count Literal Characters

## Description

Count characters with a tuple accumulator.

## Requirements

- Count characters with a tuple accumulator.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Compute the length of a string literal, which behaves like `String#length`.

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<LengthOfString<''>, 0>>,
  Expect<Equal<LengthOfString<'kumiko'>, 6>>,
  Expect<Equal<LengthOfString<'reina'>, 5>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00298-medium-length-of-string/README.md)
- [Editable source](../../../sources/type-challenges/questions/00298-medium-length-of-string/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00298-medium-length-of-string/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
