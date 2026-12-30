# Property by Key

## Description

Implement getProp<T,K extends keyof T>(obj:T,key:K):T[K]; reject nonexistent keys statically and preserve the selected property's type.

## Requirements

- Implement getProp<T,K extends keyof T>(obj:T,key:K):T[K]; reject nonexistent keys statically and preserve the selected property's type.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- The selected key determines the result type.

## Examples

```text
getProp({name:"Ada",age:20}, "age") → 20 with type number; using an unknown key is a compile error.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage2/07_generics.ts#L52)
- [Editable source](../../../sources/typescript-training/exercises/stage2/07_generics.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage2/07_generics.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
