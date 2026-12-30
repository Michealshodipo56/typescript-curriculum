# Shared Animal Behavior

## Description

Declare abstract Animal with public name:string constructor parameter, abstract speak():string, concrete describe():string returning NAME says SPEECH. Extend it as Dog whose speak returns Woof.

## Requirements

- Declare abstract Animal with public name:string constructor parameter, abstract speak():string, concrete describe():string returning NAME says SPEECH. Extend it as Dog whose speak returns Woof.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- A base class can supply shared behavior while requiring the subclass to implement a method.

## Examples

```text
new Dog("Rex").describe() → "Rex says Woof".
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage2/06_classes.ts#L66)
- [Editable source](../../../sources/typescript-training/exercises/stage2/06_classes.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage2/06_classes.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
