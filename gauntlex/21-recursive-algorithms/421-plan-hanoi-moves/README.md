# Plan Hanoi Moves

## Description

Generate legal Tower of Hanoi moves for the requested ring count.

## Requirements

- Generate legal Tower of Hanoi moves for the requested ring count.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Simulate the solution for the Tower of Hanoi puzzle. Your type should take the number of rings as input an return an array of steps to move the rings from tower A to tower B using tower C as additional. Each entry in the array should be a pair of strings `[From, To]` which denotes ring being moved `From -> To`.

[Wikipedia](https://en.wikipedia.org/wiki/Tower_of_Hanoi)
[GeeksForGeeks](https://www.geeksforgeeks.org/c-program-for-tower-of-hanoi)

## Tips

- Identify the recursive base case and shape of intermediate results. Work through a tiny tree, board or move sequence by hand.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<Hanoi<0>, []>>,
  Expect<Equal<Hanoi<1>, [['A', 'B']]>>,
  Expect<Equal<Hanoi<2>, [['A', 'C'], ['A', 'B'], ['C', 'B']]>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/30430-medium-tower-of-hanoi/README.md)
- [Editable source](../../../sources/type-challenges/questions/30430-medium-tower-of-hanoi/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/30430-medium-tower-of-hanoi/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
