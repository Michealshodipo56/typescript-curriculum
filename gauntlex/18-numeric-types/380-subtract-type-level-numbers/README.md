# Subtract Type-Level Numbers

## Description

Subtract tuple-sized nonnegative integers and return never for a negative result; preserve the compiler-depth error case.

## Requirements

- Subtract tuple-sized nonnegative integers and return never for a negative result; preserve the compiler-depth error case.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Includes a deliberate 1000-depth expected-error case. Its core operation is simpler than the upstream extreme label suggests.

### Contract details from the licensed source

Implement the type Subtraction that is ` - ` in Javascript by using BuildTuple.

If the minuend is less than the subtrahend, it should be `never`.

It's a simple version.

For example

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

```ts
Subtract<2, 1> // expect to be 1
Subtract<1, 2> // expect to be never
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/07561-extreme-subtract/README.md)
- [Editable source](../../../sources/type-challenges/questions/07561-extreme-subtract/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/07561-extreme-subtract/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
