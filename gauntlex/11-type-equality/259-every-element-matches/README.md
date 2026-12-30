# Every Element Matches

## Description

Require every tuple element to equal a target type, including special-type cases.

## Requirements

- Require every tuple element to equal a target type, including special-type cases.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Returns true if all elements of the list are equal to the second parameter passed in, false if there are any mismatches.

For example

## Tips

- Compare ordinary types with never, any and unknown. Check whether a conditional type distributes over a union or compares the union as a whole.

## Examples

```ts
type Test1 = [1, 1, 1]
type Test2 = [1, 1, 2]

type Todo = All<Test1, 1> // should be same as true
type Todo2 = All<Test2, 1> // should be same as false
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/18142-medium-all/README.md)
- [Editable source](../../../sources/type-challenges/questions/18142-medium-all/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/18142-medium-all/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
