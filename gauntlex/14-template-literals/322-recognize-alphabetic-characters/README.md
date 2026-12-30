# Recognize Alphabetic Characters

## Description

Determine whether a character is alphabetic under the supplied cases.

## Requirements

- Determine whether a character is alphabetic under the supplied cases.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Determine if the given letter is an alphabet.

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<IsAlphabet<'A'>, true>>,
  Expect<Equal<IsAlphabet<'z'>, true>>,
  Expect<Equal<IsAlphabet<'9'>, false>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/35252-medium-isalphabet/README.md)
- [Editable source](../../../sources/type-challenges/questions/35252-medium-isalphabet/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/35252-medium-isalphabet/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
