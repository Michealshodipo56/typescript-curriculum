# Validate Grouped Sudoku

## Description

Validate a completed Sudoku in the source's grouped-row representation, checking rows, columns, and boxes.

## Requirements

- Validate a completed Sudoku in the source's grouped-row representation, checking rows, columns, and boxes.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- This Sudoku representation groups rows into triples; the later task uses an ordinary 9-by-9 matrix.

### Contract details from the licensed source

Write a type that verifies [Sudoku](https://en.wikipedia.org/wiki/Sudoku) game is solved. This is based off a [challenge](https://typehero.dev/challenge/sudoku) from Advent of Typescript 2023 by TypeHero (Day 22). So kudos for them for thinking up such a neat challenge!

## Tips

- Identify the recursive base case and shape of intermediate results. Work through a tiny tree, board or move sequence by hand.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<test_sudoku_1_actual, true>>,
  Expect<Equal<test_sudoku_2_actual, true>>,
  Expect<Equal<test_sudoku_3_actual, true>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/31797-hard-sudoku/README.md)
- [Editable source](../../../sources/type-challenges/questions/31797-hard-sudoku/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/31797-hard-sudoku/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
