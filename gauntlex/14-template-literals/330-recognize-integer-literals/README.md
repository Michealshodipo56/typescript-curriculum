# Recognize Integer Literals

## Description

Retain integer literals and reject fractional or broad number types.

## Requirements

- Retain integer literals and reject fractional or broad number types.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Please complete type `Integer<T>`, type `T` inherits from `number`, if `T` is an integer return it, otherwise return `never`.

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<Integer<1>, 1>>,
  Expect<Equal<Integer<1.1>, never>>,
  Expect<Equal<Integer<1.0>, 1>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/10969-medium-integer/README.md)
- [Editable source](../../../sources/type-challenges/questions/10969-medium-integer/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/10969-medium-integer/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
