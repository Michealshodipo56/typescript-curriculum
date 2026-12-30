# Infer a Return Type

## Description

Infer a function's result type without invoking the built-in ReturnType.

## Requirements

- Infer a function's result type without invoking the built-in ReturnType.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the built-in `ReturnType<T>` generic without using it.

For example

## Tips

- Work out a small input using its exact literal types. Consider constraints before selecting or transforming members.

## Examples

```ts
const fn = (v: boolean) => {
  if (v)
    return 1
  else
    return 2
}

type a = MyReturnType<typeof fn> // should be "1 | 2"
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00002-medium-return-type/README.md)
- [Editable source](../../../sources/type-challenges/questions/00002-medium-return-type/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00002-medium-return-type/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
