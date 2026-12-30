# Join Literal Text

## Description

Join a tuple with a string/number delimiter, including the tested comma default.

## Requirements

- Join a tuple with a string/number delimiter, including the tested comma default.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Tests include an omitted separator, whose default is a comma.

### Contract details from the licensed source

Implement the type version of Array.join, Join<T, U> takes an Array T, string or number U and returns the Array T with U stitching up.

## Tips

- Distinguish literal input from broad string input. Consider empty strings and boundary characters before a recursive template match.

## Examples

```ts
type Res = Join<["a", "p", "p", "l", "e"], "-">; // expected to be 'a-p-p-l-e'
type Res1 = Join<["Hello", "World"], " ">; // expected to be 'Hello World'
type Res2 = Join<["2", "2", "2"], 1>; // expected to be '21212'
type Res3 = Join<["o"], "u">; // expected to be 'o'
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/05310-medium-join/README.md)
- [Editable source](../../../sources/type-challenges/questions/05310-medium-join/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/05310-medium-join/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
