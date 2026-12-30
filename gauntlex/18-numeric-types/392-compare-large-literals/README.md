# Compare Large Literals

## Description

Compare nonnegative integers, including large literals that cannot be represented as one tuple per unit.

## Requirements

- Compare nonnegative integers, including large literals that cannot be represented as one tuple per unit.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

In This Challenge, You should implement a type `GreaterThan<T, U>` like `T > U`

Negative numbers do not need to be considered.

For example



Good Luck!

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

```ts
GreaterThan<2, 1> //should be true
GreaterThan<1, 1> //should be false
GreaterThan<10, 100> //should be false
GreaterThan<111, 11> //should be true
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/04425-medium-greater-than/README.md)
- [Editable source](../../../sources/type-challenges/questions/04425-medium-greater-than/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/04425-medium-greater-than/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
