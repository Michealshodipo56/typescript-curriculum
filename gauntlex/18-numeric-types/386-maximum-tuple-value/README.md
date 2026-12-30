# Maximum Tuple Value

## Description

Find a tuple's maximum, returning never for empty input; retain Minimum as the upstream extension.

## Requirements

- Find a tuple's maximum, returning never for empty input; retain Minimum as the upstream extension.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Negative-number extension is not fully certified by the supplied base tests.

### Contract details from the licensed source

### Description

Implement the type `Maximum`, which takes an input type `T`, and returns the maximum value in `T`.

If `T` is an empty array, it returns `never`. **Negative numbers** are not considered.


### Advanced

Can you implement type `Minimum` inspired by `Maximum`?

## Tips

- Start with zero and one, then check a boundary or a negative input if supported. Avoid assuming large numeric literals fit in tuple-length recursion.

## Examples

```ts
Maximum<[]> // never
Maximum<[0, 2, 1]> // 2
Maximum<[1, 20, 200, 150]> // 200
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/09384-hard-maximum/README.md)
- [Editable source](../../../sources/type-challenges/questions/09384-hard-maximum/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/09384-hard-maximum/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
