# Intersect Union Members

## Description

Convert a union into an intersection, including callable members.

## Requirements

- Convert a union into an intersection, including callable members.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the advanced util type `UnionToIntersection<U>`

For example

## Tips

- Consider the empty union and a two-member union first. Distinguish ordered alternatives from the set of union members.

## Examples

```ts
type I = UnionToIntersection<'foo' | 42 | true> // expected to be 'foo' & 42 & true
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00055-hard-union-to-intersection/README.md)
- [Editable source](../../../sources/type-challenges/questions/00055-hard-union-to-intersection/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00055-hard-union-to-intersection/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
