# Infer Promise Collections

## Description

Infer PromiseAll results for readonly tuples, plain values, mixed promises, and arrays.

## Requirements

- Infer PromiseAll results for readonly tuples, plain values, mixed promises, and arrays.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Type the function `PromiseAll` that accepts an array of PromiseLike objects, the returning value should be `Promise<T>` where `T` is the resolved result array.

## Tips

- Track the parameter tuple separately from the return type. Consider which arguments remain available at each partial application.

## Examples

```ts
const promise1 = Promise.resolve(3);
const promise2 = 42;
const promise3 = new Promise<string>((resolve, reject) => {
  setTimeout(resolve, 100, 'foo');
});

// expected to be `Promise<[number, 42, string]>`
const p = PromiseAll([promise1, promise2, promise3] as const)
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00020-medium-promise-all/README.md)
- [Editable source](../../../sources/type-challenges/questions/00020-medium-promise-all/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00020-medium-promise-all/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
