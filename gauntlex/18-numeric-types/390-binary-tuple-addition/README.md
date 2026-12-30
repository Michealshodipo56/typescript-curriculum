# Binary Tuple Addition

## Description

Add equal-length binary tuples using binary carry without conversion to decimal.

## Requirements

- Add equal-length binary tuples using binary carry without conversion to decimal.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Binary addition forbids conversion outside binary; include the final carry.

### Contract details from the licensed source

Implement `BinaryAdd` to add two binary numbers together. The numbers should not be translated out of binary at any point.

Note the two inputs will always have the same length.

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<BinaryAdd<[1], [1]>, [1, 0]>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/32532-hard-binary-addition/README.md)
- [Editable source](../../../sources/type-challenges/questions/32532-hard-binary-addition/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/32532-hard-binary-addition/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
