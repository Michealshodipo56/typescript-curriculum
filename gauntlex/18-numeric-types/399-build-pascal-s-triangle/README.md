# Build Pascal's Triangle

## Description

Construct Pascal's triangle with the requested number of rows.

## Requirements

- Construct Pascal's triangle with the requested number of rows.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Build Pascal rows with tuple arithmetic; keep recursion termination explicit.

### Contract details from the licensed source

Given a number N, construct the Pascal's triangle with N rows.
[Wikipedia](https://en.wikipedia.org/wiki/Pascal%27s_triangle)

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<Pascal<1>, [[1]]>>,
  Expect<Equal<Pascal<3>, [[1], [1, 1], [1, 2, 1]]>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/30958-medium-pascals-triangle/README.md)
- [Editable source](../../../sources/type-challenges/questions/30958-medium-pascals-triangle/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/30958-medium-pascals-triangle/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
