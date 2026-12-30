# Collect Tuple Members

## Description

Convert a tuple's element types into a union.

## Requirements

- Convert a tuple's element types into a union.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement a generic `TupleToUnion<T>` which covers the values of a tuple to its values union.

For example

## Tips

- Work out a small input using its exact literal types. Consider constraints before selecting or transforming members.

## Examples

```ts
type Arr = ['1', '2', '3']

type Test = TupleToUnion<Arr> // expected to be '1' | '2' | '3'
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00010-medium-tuple-to-union/README.md)
- [Editable source](../../../sources/type-challenges/questions/00010-medium-tuple-to-union/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00010-medium-tuple-to-union/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
