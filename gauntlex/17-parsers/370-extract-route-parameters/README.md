# Extract Route Parameters

## Description

Collect colon-prefixed URL parameter names into a union.

## Requirements

- Collect colon-prefixed URL parameter names into a union.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

You're required to implement a type-level parser to parse URL params string into an Union.

## Tips

- Write out a small accepted input and an invalid input, showing each token boundary. Identify how to stop recursion on empty input.

## Examples

```ts
ParseUrlParams<':id'> // id
ParseUrlParams<'posts/:id'> // id
ParseUrlParams<'posts/:id/:user'> // id | user
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/09616-medium-parse-url-params/README.md)
- [Editable source](../../../sources/type-challenges/questions/09616-medium-parse-url-params/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/09616-medium-parse-url-params/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
