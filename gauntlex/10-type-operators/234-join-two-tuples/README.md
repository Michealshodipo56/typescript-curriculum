# Join Two Tuples

## Description

Concatenate tuple types, preserving left-to-right positions and readonly input compatibility.

## Requirements

- Concatenate tuple types, preserving left-to-right positions and readonly input compatibility.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the JavaScript `Array.concat` function in the type system. A type takes the two arguments. The output should be a new array that includes inputs in ltr order

## Tips

- Work out a small input using its exact literal types. Consider constraints before selecting or transforming members.

## Examples

```ts
type Result = Concat<[1], [2]> // expected to be [1, 2]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00533-easy-concat/README.md)
- [Editable source](../../../sources/type-challenges/questions/00533-easy-concat/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00533-easy-concat/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
