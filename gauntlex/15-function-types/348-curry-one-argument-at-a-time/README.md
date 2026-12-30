# Curry One Argument at a Time

## Description

Curry a function into one-argument stages while preserving each argument and the final return type.

## Requirements

- Curry a function into one-argument stages while preserving each argument and the final return type.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

> TypeScript 4.0 is recommended in this challenge

[Currying](https://en.wikipedia.org/wiki/Currying) is the technique of converting a function that takes multiple arguments into a sequence of functions that each take a single argument. 


The function passed to `Currying` may have multiple arguments, you need to correctly type it.

In this challenge, the curried function only accept one argument at a time. Once all the argument is assigned, it should return its result.

## Tips

- Track the parameter tuple separately from the return type. Consider which arguments remain available at each partial application.

## Examples

```ts
const add = (a: number, b: number) => a + b
const three = add(1, 2)

const curriedAdd = Currying(add)
const five = curriedAdd(2)(3)
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00017-hard-currying-1/README.md)
- [Editable source](../../../sources/type-challenges/questions/00017-hard-currying-1/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00017-hard-currying-1/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
