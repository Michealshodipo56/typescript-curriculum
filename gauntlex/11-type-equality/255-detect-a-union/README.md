# Detect a Union

## Description

Detect a union while handling unions absorbed by any, unknown, or broader members.

## Requirements

- Detect a union while handling unions absorbed by any, unknown, or broader members.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement a type `IsUnion`, which takes an input type `T` and returns whether `T` resolves to a union type.

## Tips

- Compare ordinary types with never, any and unknown. Check whether a conditional type distributes over a union or compares the union as a whole.

## Examples

```ts
type case1 = IsUnion<string> // false
type case2 = IsUnion<string | number> // true
type case3 = IsUnion<[string | number]> // false
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/01097-medium-isunion/README.md)
- [Editable source](../../../sources/type-challenges/questions/01097-medium-isunion/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/01097-medium-isunion/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
