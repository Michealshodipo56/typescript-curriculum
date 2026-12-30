# Union Members by Key

## Description

Select every object-union member that contains a requested key.

## Requirements

- Select every object-union member that contains a requested key.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Find the object containing the key in the union type by the key. It  takes two parameters: a union of object types and a key name.

## Tips

- Work out a small input using its exact literal types. Consider constraints before selecting or transforming members.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<UnionToObjectFromKey<Foo | Bar, 'foo'>, Foo>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/33763-hard-union-to-object-from-key/README.md)
- [Editable source](../../../sources/type-challenges/questions/33763-hard-union-to-object-from-key/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/33763-hard-union-to-object-from-key/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
