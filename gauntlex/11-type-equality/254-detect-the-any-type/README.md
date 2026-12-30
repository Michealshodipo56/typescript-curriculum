# Detect the Any Type

## Description

Distinguish any from unknown, never, and ordinary types.

## Requirements

- Distinguish any from unknown, never, and ordinary types.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Sometimes it's useful to detect if you have a value with `any` type. This is especially helpful while working with third-party Typescript modules, which can export `any` values in the module API. It's also good to know about `any` when you're suppressing implicitAny checks.

So, let's write a utility type `IsAny<T>`, which takes input type `T`. If `T` is `any`, return `true`, otherwise, return `false`.

## Tips

- Compare ordinary types with never, any and unknown. Check whether a conditional type distributes over a union or compares the union as a whole.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<IsAny<any>, true>>,
  Expect<Equal<IsAny<undefined>, false>>,
  Expect<Equal<IsAny<unknown>, false>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00223-hard-isany/README.md)
- [Editable source](../../../sources/type-challenges/questions/00223-hard-isany/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00223-hard-isany/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
