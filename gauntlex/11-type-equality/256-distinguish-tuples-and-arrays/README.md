# Distinguish Tuples and Arrays

## Description

Distinguish tuples from arrays, readonly tuples, and non-array objects.

## Requirements

- Distinguish tuples from arrays, readonly tuples, and non-array objects.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement a type typescript
type case1 = IsTuple<[number]> // true
type case2 = IsTuple<readonly [number]> // true
type case3 = IsTuple<number[]> // false
```

## Tips

- Compare ordinary types with never, any and unknown. Check whether a conditional type distributes over a union or compares the union as a whole.

## Examples

```IsTuple```, which takes an input type ```T``` and returns whether ```T``` is tuple type.

For example:

```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/04484-medium-istuple/README.md)
- [Editable source](../../../sources/type-challenges/questions/04484-medium-istuple/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/04484-medium-istuple/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
