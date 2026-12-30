# Dictionary Lookup

## Description

Define StringDictionary with a string index signature returning string. Create translations with at least two entries; implement lookup(dict: StringDictionary,key: string): string | undefined returning the matching value or undefined for absence.

## Requirements

- Define StringDictionary with a string index signature returning string. Create translations with at least two entries; implement lookup(dict: StringDictionary,key: string): string | undefined returning the matching value or undefined for absence.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.
- The shared config does not enable noUncheckedIndexedAccess, despite the comment implying it. Keep the explicit string | undefined return and test missing keys.

## Tips

- A string index signature does not guarantee that a particular key exists at runtime.

## Examples

```text
lookup({en:"Hello"}, "fr") → undefined.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage2/05_interfaces.ts#L57)
- [Editable source](../../../sources/typescript-training/exercises/stage2/05_interfaces.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage2/05_interfaces.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
