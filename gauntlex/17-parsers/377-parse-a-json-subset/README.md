# Parse a JSON Subset

## Description

Parse the supported JSON subset into nested types; reject invalid input and unsupported numbers rather than claiming a full JSON parser.

## Requirements

- Parse the supported JSON subset into nested types; reject invalid input and unsupported numbers rather than claiming a full JSON parser.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- This grammar accepts no numbers or Unicode escapes; do not assume it is a complete JSON implementation.

### Contract details from the licensed source

You're required to implement a type-level partly parser to parse JSON string into a object literal type.

Requirements:
 - `Numbers` and `Unicode escape (\uxxxx)` in JSON can be ignored. You needn't to parse them.

## Tips

- Write out a small accepted input and an invalid input, showing each token boundary. Identify how to stop recursion on empty input.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<Parse<'{}'>, {}>>,
  Expect<Equal<Parse<'[]'>, []>>,
  Expect<Equal<Parse<'[1]'>, never>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/06228-extreme-json-parser/README.md)
- [Editable source](../../../sources/type-challenges/questions/06228-extreme-json-parser/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/06228-extreme-json-parser/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
