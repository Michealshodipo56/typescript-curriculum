# First Type Signal

## Description

Replace the placeholder with string and learn how Equal, Expect, and NotAny enforce a type contract.

## Requirements

- Replace the placeholder with string and learn how Equal, Expect, and NotAny enforce a type contract.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Hello, World!

In Type Challenges, we use the type system itself to do the assertion.

For this challenge, you will need to change the following code to make the tests pass (no type check errors).

## Tips

- Work out a small input using its exact literal types. Consider constraints before selecting or transforming members.

## Examples

The expected compile-time contract is:

```ts
type test = Expect<Equal<HelloWorld, string>>
```

`HelloWorld` starts as an incomplete placeholder in the editable template.

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00013-warm-hello-world/README.md)
- [Editable source](../../../sources/type-challenges/questions/00013-warm-hello-world/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00013-warm-hello-world/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
