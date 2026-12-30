# Encode and Decode Runs

## Description

Implement both run-length encoding and decoding.

## Requirements

- Implement both run-length encoding and decoding.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Only one example is asserted; passing it does not prove robust general run-length encoding.

### Contract details from the licensed source

Given a `string` sequence of a letters f.e. `AAABCCXXXXXXY`. Return run-length encoded string `3AB2C6XY`.
Also make a decoder for that string.

## Tips

- Write out a small accepted input and an invalid input, showing each token boundary. Identify how to stop recursion on empty input.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<RLE.Encode<'AAABCCXXXXXXY'>, '3AB2C6XY'>>,
  Expect<Equal<RLE.Decode<'3AB2C6XY'>, 'AAABCCXXXXXXY'>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/14188-hard-run-length-encoding/README.md)
- [Editable source](../../../sources/type-challenges/questions/14188-hard-run-length-encoding/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/14188-hard-run-length-encoding/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
