# Decimal String Addition

## Description

Add nonnegative string, number, or bigint inputs and return a decimal string with carry handling.

## Requirements

- Add nonnegative string, number, or bigint inputs and return a decimal string with carry handling.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement a type `Sum<A, B>` that summing two non-negative integers and returns the sum as a string. Numbers can be specified as a string, number, or bigint.

For example,

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

```ts
type T0 = Sum<2, 3> // '5'
type T1 = Sum<'13', '21'> // '34'
type T2 = Sum<'328', 7> // '335'
type T3 = Sum<1_000_000_000_000n, '123'> // '1000000000123'
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00476-extreme-sum/README.md)
- [Editable source](../../../sources/type-challenges/questions/00476-extreme-sum/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00476-extreme-sum/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
