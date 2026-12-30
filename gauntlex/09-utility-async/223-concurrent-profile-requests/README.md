# Concurrent Profile Requests

## Description

Implement fetchProfiles(ids:number[]): Promise<Profile[]> using concurrent fetchProfile calls and Promise.all. Keep order; empty input resolves to empty array.

## Requirements

- Implement fetchProfiles(ids:number[]): Promise<Profile[]> using concurrent fetchProfile calls and Promise.all. Keep order; empty input resolves to empty array.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- Promise.all retains input order even if promises resolve at different times.

## Examples

```text
await fetchProfiles([2,1]) → [{id:2,name:"user-2"},{id:1,name:"user-1"}].
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage3/12_async.ts#L49)
- [Editable source](../../../sources/typescript-training/exercises/stage3/12_async.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage3/12_async.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
