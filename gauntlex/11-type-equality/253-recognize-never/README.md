# Recognize Never

## Description

Recognize never without accidentally distributing over an empty union.

## Requirements

- Recognize never without accidentally distributing over an empty union.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement a type IsNever, which takes input type `T`.
If the type of resolves to `never`, return `true`, otherwise `false`.

## Tips

- Compare ordinary types with never, any and unknown. Check whether a conditional type distributes over a union or compares the union as a whole.

## Examples

```ts
type A = IsNever<never> // expected to be true
type B = IsNever<undefined> // expected to be false
type C = IsNever<null> // expected to be false
type D = IsNever<[]> // expected to be false
type E = IsNever<number> // expected to be false
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/01042-medium-isnever/README.md)
- [Editable source](../../../sources/type-challenges/questions/01042-medium-isnever/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/01042-medium-isnever/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
