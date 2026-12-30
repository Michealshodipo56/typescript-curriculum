# Convert to Kebab Case

## Description

Convert camelCase or PascalCase text into kebab-case using the supplied boundary rules.

## Requirements

- Convert camelCase or PascalCase text into kebab-case using the supplied boundary rules.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Replace the `camelCase` or `PascalCase` string with `kebab-case`.

`FooBarBaz` -> `foo-bar-baz`

For example

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

```ts
type FooBarBaz = KebabCase<"FooBarBaz">
const foobarbaz: FooBarBaz = "foo-bar-baz"

type DoNothing = KebabCase<"do-nothing">
const doNothing: DoNothing = "do-nothing"
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00612-medium-kebabcase/README.md)
- [Editable source](../../../sources/type-challenges/questions/00612-medium-kebabcase/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00612-medium-kebabcase/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
