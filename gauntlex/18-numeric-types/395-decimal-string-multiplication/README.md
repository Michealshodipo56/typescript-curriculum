# Decimal String Multiplication

## Description

Multiply the same input forms, building on the preceding arbitrary-length addition task.

## Requirements

- Multiply the same input forms, building on the preceding arbitrary-length addition task.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Explicitly builds on Sum; digit multiplication follows digit addition.

### Contract details from the licensed source

**This challenge continues from [476 - Sum](https://tsch.js.org/476), it is recommended that you finish that one first, and modify your code based on it to start this challenge.**

Implement a type `Multiply<A, B>` that multiplies two non-negative integers and returns their product as a string. Numbers can be specified as string, number, or bigint.

For example,

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

```ts
type T0 = Multiply<2, 3> // '6'
type T1 = Multiply<3, '5'> // '15'
type T2 = Multiply<'4', 10> // '40'
type T3 = Multiply<0, 16> // '0'
type T4 = Multiply<'13', '21'> // '273'
type T5 = Multiply<'43423', 321543n> // '13962361689'
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00517-extreme-multiply/README.md)
- [Editable source](../../../sources/type-challenges/questions/00517-extreme-multiply/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00517-extreme-multiply/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
