# Unsigned Decimal Text

## Description

Convert signed string, number, or bigint literals into an unsigned decimal string.

## Requirements

- Convert signed string, number, or bigint literals into an unsigned decimal string.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the `Absolute` type. A type that take string, number or bigint. The output should be a positive number string

For example

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

```ts
type Test = -100
type Result = Absolute<Test> // expected to be "100"
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00529-medium-absolute/README.md)
- [Editable source](../../../sources/type-challenges/questions/00529-medium-absolute/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00529-medium-absolute/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
