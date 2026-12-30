# Resolve a Property Path

## Description

Resolve a dotted property path, respecting literal dotted keys and returning never for missing paths.

## Requirements

- Resolve a dotted property path, respecting literal dotted keys and returning never for missing paths.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- A literal dotted key takes precedence over recursively traversing its segments; missing paths yield never.

### Contract details from the licensed source

The [`get` function in lodash](https://lodash.com/docs/4.17.15#get) is a quite convenient helper for accessing nested values in JavaScript. However, when we come to TypeScript, using functions like this will make you lose the type information. With TS 4.1's upcoming [Template Literal Types](https://devblogs.microsoft.com/typescript/announcing-typescript-4-1-beta/#template-literal-types) feature, properly typing `get` becomes possible. Can you implement it?

For example,



Accessing arrays is not required in this challenge.

## Tips

- Distinguish leaf values from recursive objects, tuples and arrays. Decide what happens when the requested path is absent.

## Examples

```ts
type Data = {
  foo: {
    bar: {
      value: 'foobar',
      count: 6,
    },
    included: true,
  },
  hello: 'world'
}
  
type A = Get<Data, 'hello'> // 'world'
type B = Get<Data, 'foo.bar.count'> // 6
type C = Get<Data, 'foo.bar'> // { value: 'foobar', count: 6 }
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00270-hard-typed-get/README.md)
- [Editable source](../../../sources/type-challenges/questions/00270-hard-typed-get/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00270-hard-typed-get/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
