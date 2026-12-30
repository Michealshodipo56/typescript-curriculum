# Uppercase Literal Text

## Description

Uppercase the complete string while preserving non-letter characters and whitespace.

## Requirements

- Uppercase the complete string while preserving non-letter characters and whitespace.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement `Uppercase<T>`, convert all letter to uppercase

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<MyUppercase<'a'>, 'A'>>,
  Expect<Equal<MyUppercase<'Z'>, 'Z'>>,
  Expect<Equal<MyUppercase<'A z h yy 😃cda\n\t  a   '>, 'A Z H YY 😃CDA\n\t  A   '>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/35991-medium-myuppercase/README.md)
- [Editable source](../../../sources/type-challenges/questions/35991-medium-myuppercase/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/35991-medium-myuppercase/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
