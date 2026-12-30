# Convert to Camel Case

## Description

Convert snake_case to camelCase while matching repeated/trailing underscore behavior.

## Requirements

- Convert snake_case to camelCase while matching repeated/trailing underscore behavior.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement `CamelCase<T>` which converts `snake_case` string to `camelCase`.

For example

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

```ts
type camelCase1 = CamelCase<'hello_world_with_types'> // expected to be 'helloWorldWithTypes'
type camelCase2 = CamelCase<'HELLO_WORLD_WITH_TYPES'> // expected to be same as previous one
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00114-hard-camelcase/README.md)
- [Editable source](../../../sources/type-challenges/questions/00114-hard-camelcase/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00114-hard-camelcase/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
