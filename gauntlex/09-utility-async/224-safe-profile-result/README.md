# Safe Profile Result

## Description

Given Profile and Result<T>, implement safeFetchProfile(id:number):Promise<Result<Profile>>. Positive id calls fetchProfile and returns success; other ids return error invalid id without throwing. Discuss unexpected failures without pretending the static type prevents rejection.

## Requirements

- Given Profile and Result<T>, implement safeFetchProfile(id:number):Promise<Result<Profile>>. Positive id calls fetchProfile and returns success; other ids return error invalid id without throwing. Discuss unexpected failures without pretending the static type prevents rejection.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.
- The intended Result wrapper still needs runtime exception reasoning; a type signature alone cannot guarantee a promise never rejects.

## Tips

- Report invalid input as a result rather than a rejected promise.

## Examples

```text
await safeFetchProfile(0) → {ok:false,error:"invalid id"}; await safeFetchProfile(1) → {ok:true,value:{id:1,name:"user-1"}}.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage3/12_async.ts#L60)
- [Editable source](../../../sources/typescript-training/exercises/stage3/12_async.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage3/12_async.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
