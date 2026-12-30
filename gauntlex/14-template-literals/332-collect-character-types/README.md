# Collect Character Types

## Description

Collect a string's characters into a union.

## Requirements

- Collect a string's characters into a union.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the String to Union type. Type take string argument. The output should be a union of input letters

For example

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

```ts
type Test = "123"
type Result = StringToUnion<Test> // expected to be "1" | "2" | "3"
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00531-medium-string-to-union/README.md)
- [Editable source](../../../sources/type-challenges/questions/00531-medium-string-to-union/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00531-medium-string-to-union/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
