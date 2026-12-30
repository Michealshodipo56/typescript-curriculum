# Capitalize Nested Keys

## Description

Capitalize object keys recursively, including objects inside tuples.

## Requirements

- Capitalize object keys recursively, including objects inside tuples.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Capitalize the key of the object, and if the value is an array, iterate through the objects in the array.

## Tips

- Distinguish leaf values from recursive objects, tuples and arrays. Decide what happens when the requested path is absent.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<Foo, CapitalizeNestObjectKeys<foo>>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/09775-hard-capitalize-nest-object-keys/README.md)
- [Editable source](../../../sources/type-challenges/questions/09775-hard-capitalize-nest-object-keys/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/09775-hard-capitalize-nest-object-keys/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
