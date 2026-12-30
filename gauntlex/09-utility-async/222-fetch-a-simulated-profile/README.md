# Fetch a Simulated Profile

## Description

Given Profile={id:number;name:string} and delay from the previous task, implement async fetchProfile(id:number): Promise<Profile>. Await delay(10), then return the requested id and name user-ID.

## Requirements

- Given Profile={id:number;name:string} and delay from the previous task, implement async fetchProfile(id:number): Promise<Profile>. Await delay(10), then return the requested id and name user-ID.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- An async function wraps its returned value in a promise.

## Examples

```text
await fetchProfile(7) → {id:7,name:"user-7"}.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage3/12_async.ts#L35)
- [Editable source](../../../sources/typescript-training/exercises/stage3/12_async.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage3/12_async.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
