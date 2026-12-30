# Infer Parameter Types

## Description

Infer a function's parameter tuple, including a function with no parameters.

## Requirements

- Infer a function's parameter tuple, including a function with no parameters.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the built-in Parameters<T> generic without using it.

## Tips

- Work out a small input using its exact literal types. Consider constraints before selecting or transforming members.

## Examples

```ts
const foo = (arg1: string, arg2: number): void => {}

type FunctionParamsType = MyParameters<typeof foo> // [arg1: string, arg2: number]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/03312-easy-parameters/README.md)
- [Editable source](../../../sources/type-challenges/questions/03312-easy-parameters/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/03312-easy-parameters/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
