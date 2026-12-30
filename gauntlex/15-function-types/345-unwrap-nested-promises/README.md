# Unwrap Nested Promises

## Description

Recursively extract promise or thenable results, including nested wrappers.

## Requirements

- Recursively extract promise or thenable results, including nested wrappers.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Includes recursive Promise and thenable cases despite the upstream easy label.

### Contract details from the licensed source

If we have a type which is a wrapped type like Promise, how can we get the type which is inside the wrapped type?

For example: if we have `Promise<ExampleType>` how to get ExampleType?



> This question is ported from the [original article](https://dev.to/macsikora/advanced-typescript-exercises-question-1-45k4) by [@maciejsikora](https://github.com/maciejsikora)

## Tips

- Track the parameter tuple separately from the return type. Consider which arguments remain available at each partial application.

## Examples

```ts
type ExampleType = Promise<string>

type Result = MyAwaited<ExampleType> // string
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00189-easy-awaited/README.md)
- [Editable source](../../../sources/type-challenges/questions/00189-easy-awaited/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00189-easy-awaited/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
