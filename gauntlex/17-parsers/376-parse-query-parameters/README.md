# Parse Query Parameters

## Description

Parse query strings into objects with flags, repeated keys, distinct-value tuples, and duplicate-value deduplication.

## Requirements

- Parse query strings into objects with flags, repeated keys, distinct-value tuples, and duplicate-value deduplication.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Deduplicate query values in order and distinguish flags. This is not a URL-decoding exercise.

### Contract details from the licensed source

You're required to implement a type-level parser to parse URL query string into a object literal type.

Some detailed requirements:

- Value of a key in query string can be ignored but still be parsed to `true`. For example, `'key'` is without value, so the parser result is `{ key: true }`.
- Duplicated keys must be merged into one. If there are different values with the same key, values must be merged into a tuple type.
- When a key has only one value, that value can't be wrapped into a tuple type.
- If values with the same key appear more than once, it must be treated as once. For example, `key=value&key=value` must be treated as `key=value` only.

## Tips

- Write out a small accepted input and an invalid input, showing each token boundary. Identify how to stop recursion on empty input.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<ParseQueryString<''>, {}>>,
  Expect<Equal<ParseQueryString<'k1'>, { k1: true }>>,
  Expect<Equal<ParseQueryString<'k1&k1'>, { k1: true }>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00151-extreme-query-string-parser/README.md)
- [Editable source](../../../sources/type-challenges/questions/00151-extreme-query-string-parser/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00151-extreme-query-string-parser/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
