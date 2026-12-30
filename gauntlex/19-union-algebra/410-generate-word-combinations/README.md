# Generate Word Combinations

## Description

Generate nonempty ordered combinations of words separated by spaces.

## Requirements

- Generate nonempty ordered combinations of words separated by spaces.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Given an array of strings, do Permutation & Combination.
It's also useful for the prop types like video [controlsList](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/controlsList)

## Tips

- Consider the empty union and a two-member union first. Distinguish ordered alternatives from the set of union members.

## Examples

```ts
// expected to be `"foo" | "bar" | "baz" | "foo bar" | "foo bar baz" | "foo baz" | "foo baz bar" | "bar foo" | "bar foo baz" | "bar baz" | "bar baz foo" | "baz foo" | "baz foo bar" | "baz bar" | "baz bar foo"`
type Keys = Combination<['foo', 'bar', 'baz']>
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/08767-medium-combination/README.md)
- [Editable source](../../../sources/type-challenges/questions/08767-medium-combination/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/08767-medium-combination/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
