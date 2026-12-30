# Type-Level Truthiness

## Description

Implement the challenge's Python-like truthiness rules, including empty arrays and objects.

## Requirements

- Implement the challenge's Python-like truthiness rules, including empty arrays and objects.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Uses the specified empty-value convention (including empty arrays/objects), which differs from JavaScript truthiness.

### Contract details from the licensed source

Implement Python liked `any` function in the type system. A type takes the Array and returns `true` if any element of the Array is true. If the Array is empty, return `false`.

## Tips

- Compare ordinary types with never, any and unknown. Check whether a conditional type distributes over a union or compares the union as a whole.

## Examples

```ts
type Sample1 = AnyOf<[1, "", false, [], {}]> // expected to be true.
type Sample2 = AnyOf<[0, "", false, [], {}]> // expected to be false.
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00949-medium-anyof/README.md)
- [Editable source](../../../sources/type-challenges/questions/00949-medium-anyof/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00949-medium-anyof/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
