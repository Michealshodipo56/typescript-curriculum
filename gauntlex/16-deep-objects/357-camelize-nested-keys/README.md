# Camelize Nested Keys

## Description

Convert snake_case object keys into camelCase across nested objects and tuples.

## Requirements

- Convert snake_case object keys into camelCase across nested objects and tuples.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement Camelize which converts object from snake_case to to camelCase

## Tips

- Distinguish leaf values from recursive objects, tuples and arrays. Decide what happens when the requested path is absent.

## Examples

```ts
Camelize<{
  some_prop: string, 
  prop: { another_prop: string },
  array: [{ snake_case: string }]
}>

// expected to be
// {
//   someProp: string, 
//   prop: { anotherProp: string },
//   array: [{ snakeCase: string }]
// }
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/01383-hard-camelize/README.md)
- [Editable source](../../../sources/type-challenges/questions/01383-hard-camelize/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/01383-hard-camelize/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
