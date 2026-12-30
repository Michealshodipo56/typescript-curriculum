# Parse a Numeric Literal

## Description

Convert valid numeric text into a numeric literal and return never for the tested invalid text; do not use JavaScript parseInt prefix acceptance as the contract.

## Requirements

- Convert valid numeric text into a numeric literal and return never for the tested invalid text; do not use JavaScript parseInt prefix acceptance as the contract.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Convert a string literal to a number, which behaves like `Number.parseInt`.

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<ToNumber<'0'>, 0>>,
  Expect<Equal<ToNumber<'5'>, 5>>,
  Expect<Equal<ToNumber<'12'>, 12>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00300-hard-string-to-number/README.md)
- [Editable source](../../../sources/type-challenges/questions/00300-hard-string-to-number/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00300-hard-string-to-number/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
