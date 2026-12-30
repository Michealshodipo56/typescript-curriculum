# Product Contract

## Description

Define Product with readonly id:number, name:string, price:number, optional description:string. Declare book: Product using id 1, name Thinking, Fast and Slow, price 19.99 and no description.

## Requirements

- Define Product with readonly id:number, name:string, price:number, optional description:string. Declare book: Product using id 1, name Thinking, Fast and Slow, price 19.99 and no description.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- Optionality and readonly are independent modifiers.

## Examples

```text
book has id 1 and price 19.99, with no description; attempting to reassign book.id must fail compilation.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage2/05_interfaces.ts#L18)
- [Editable source](../../../sources/typescript-training/exercises/stage2/05_interfaces.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage2/05_interfaces.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
