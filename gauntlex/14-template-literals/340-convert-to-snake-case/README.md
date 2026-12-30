# Convert to Snake Case

## Description

Convert camelCase strings and string unions into snake_case.

## Requirements

- Convert camelCase strings and string unions into snake_case.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Create a `SnakeCase<T>` generic that turns a string formatted in **camelCase** into a string formatted in **snake_case**.

A few examples:

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

```ts
type res1 = SnakeCase<"hello">; // => "hello"
type res2 = SnakeCase<"userName">; // => "user_name"
type res3 = SnakeCase<"getElementById">; // => "get_element_by_id"
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/19458-hard-snakecase/README.md)
- [Editable source](../../../sources/type-challenges/questions/19458-hard-snakecase/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/19458-hard-snakecase/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
