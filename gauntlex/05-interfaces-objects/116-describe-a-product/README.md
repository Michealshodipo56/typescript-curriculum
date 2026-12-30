# Describe a Product

## Description

Given Product from the previous task, implement describe(p: Product): string. Format name followed by space and ($price); if description exists, insert space, em dash, space and description between name and price. Check the optional field rather than asserting it.

## Requirements

- Given Product from the previous task, implement describe(p: Product): string. Format name followed by space and ($price); if description exists, insert space, em dash, space and description between name and price. Check the optional field rather than asserting it.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- Check whether the optional field exists before using it.

## Examples

```text
describe({id:1,name:"Pen",price:2}) → "Pen ($2)"; with description "Blue" → "Pen — Blue ($2)".
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage2/05_interfaces.ts#L32)
- [Editable source](../../../sources/typescript-training/exercises/stage2/05_interfaces.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage2/05_interfaces.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
