# Typed Success or Error

## Description

Define generic Result<T> with success {ok:true;value:T} and failure {ok:false;error:string}; implement unwrap<T>(r: Result<T>): T returning successful value or throwing Error(r.error).

## Requirements

- Define generic Result<T> with success {ok:true;value:T} and failure {ok:false;error:string}; implement unwrap<T>(r: Result<T>): T returning successful value or throwing Error(r.error).
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- Use the success flag to access either value or error safely.

## Examples

```text
unwrap({ok:true,value:5}) → 5; unwrap({ok:false,error:"missing"}) throws Error("missing").
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage2/08_discriminated_unions.ts#L77)
- [Editable source](../../../sources/typescript-training/exercises/stage2/08_discriminated_unions.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage2/08_discriminated_unions.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
