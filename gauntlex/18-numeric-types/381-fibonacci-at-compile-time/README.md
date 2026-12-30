# Fibonacci at Compile Time

## Description

Compute the Fibonacci value using the source's one-based sequence.

## Requirements

- Compute the Fibonacci value using the source's one-based sequence.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement a generic `Fibonacci<T>` that takes a number `T` and returns its corresponding [Fibonacci number](https://en.wikipedia.org/wiki/Fibonacci_number).

The sequence starts:
1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, ...

For example

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

```ts
type Result1 = Fibonacci<3> // 2
type Result2 = Fibonacci<8> // 21
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/04182-medium-fibonacci-sequence/README.md)
- [Editable source](../../../sources/type-challenges/questions/04182-medium-fibonacci-sequence/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/04182-medium-fibonacci-sequence/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
