# Find Substring Positions

## Description

Return every starting index of a substring, including overlapping matches.

## Requirements

- Return every starting index of a substring, including overlapping matches.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Matches can overlap; an empty pattern yields an empty result.

### Contract details from the licensed source

Given a pattern string P and a text string T, implement the type `FindAll<T, P>` that returns an Array that contains all indices (0-indexed) from T where P matches.

## Tips

- Write out a small accepted input and an invalid input, showing each token boundary. Identify how to stop recursion on empty input.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<FindAll<'Collection of TypeScript type challenges', 'Type'>, [14]>>,
  Expect<Equal<FindAll<'Collection of TypeScript type challenges', 'pe'>, [16, 27]>>,
  Expect<Equal<FindAll<'Collection of TypeScript type challenges', ''>, []>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/21104-medium-findall/README.md)
- [Editable source](../../../sources/type-challenges/questions/21104-medium-findall/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/21104-medium-findall/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
