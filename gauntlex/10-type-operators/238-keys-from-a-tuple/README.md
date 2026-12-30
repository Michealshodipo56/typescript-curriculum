# Keys from a Tuple

## Description

Turn a readonly tuple of legal property keys into a key-to-itself object type.

## Requirements

- Turn a readonly tuple of legal property keys into a key-to-itself object type.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Given an array, transform it into an object type and the key/value must be in the provided array.

## Tips

- Work out a small input using its exact literal types. Consider constraints before selecting or transforming members.

## Examples

```ts
const tuple = ['tesla', 'model 3', 'model X', 'model Y'] as const

type result = TupleToObject<typeof tuple> // expected { 'tesla': 'tesla', 'model 3': 'model 3', 'model X': 'model X', 'model Y': 'model Y'}
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00011-easy-tuple-to-object/README.md)
- [Editable source](../../../sources/type-challenges/questions/00011-easy-tuple-to-object/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00011-easy-tuple-to-object/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
