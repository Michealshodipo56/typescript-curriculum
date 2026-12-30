# Fluent Configuration

## Description

Accumulate option keys and values through a fluent interface and enforce duplicate-key errors from the tests.

## Requirements

- Accumulate option keys and values through a fluent interface and enforce duplicate-key errors from the tests.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Duplicate keys are tested despite no-repeat wording; preserve expected diagnostics and the downstream replacement shape.

### Contract details from the licensed source

Chainable options are commonly used in Javascript. But when we switch to TypeScript, can you properly type it?

In this challenge, you need to type an object or a class - whatever you like - to provide two function `option(key, value)` and `get()`. In `option`, you can extend the current config type by the given key and value. We should about to access the final result via `get`.

For example



You don't need to write any js/ts logic to handle the problem - just in type level. 

You can assume that `key` only accepts `string` and the `value` can be anything - just leave it as-is. Same `key` won't be passed twice.

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```ts
declare const config: Chainable

const result = config
  .option('foo', 123)
  .option('name', 'type-challenges')
  .option('bar', { value: 'Hello World' })
  .get()

// expect the type of result to be:
interface Result {
  foo: number
  name: string
  bar: {
    value: string
  }
}
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00012-medium-chainable-options/README.md)
- [Editable source](../../../sources/type-challenges/questions/00012-medium-chainable-options/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00012-medium-chainable-options/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
