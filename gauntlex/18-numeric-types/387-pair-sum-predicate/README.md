# Pair Sum Predicate

## Description

Determine whether two distinct array positions add to a target.

## Requirements

- Determine whether two distinct array positions add to a target.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Given an array of integers `nums` and an integer `target`, return true if two numbers such that they add up to `target`.

For example

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

```ts
type sum1 = TwoSum<[3, 2, 4], 6> // true
type sum2 = TwoSum<[2, 7, 11, 15], 15> // false
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/08804-hard-two-sum/README.md)
- [Editable source](../../../sources/type-challenges/questions/08804-hard-two-sum/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/08804-hard-two-sum/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
