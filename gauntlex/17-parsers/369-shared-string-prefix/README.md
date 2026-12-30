# Shared String Prefix

## Description

Find the longest common prefix of a tuple of strings.

## Requirements

- Find the longest common prefix of a tuple of strings.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

### Longest Common Prefix

Write a type, `LongestCommonPrefix` that returns the longest common prefix string amongst a tuple of strings.

If there is no common prefix, return an empty string `""`.


Inspired by [LeetCode 14. Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/description/)

## Tips

- Write out a small accepted input and an invalid input, showing each token boundary. Identify how to stop recursion on empty input.

## Examples

```ts
type Common = LongestCommonPrefix<["flower", "flow", "flight"]>
//   ?^ "fl"

type Uncommon = LongestCommonPrefix<["dog", "racecar", "race"]>
//   ?^ ""
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/35045-medium-longest-common-prefix/README.md)
- [Editable source](../../../sources/type-challenges/questions/35045-medium-longest-common-prefix/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/35045-medium-longest-common-prefix/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
