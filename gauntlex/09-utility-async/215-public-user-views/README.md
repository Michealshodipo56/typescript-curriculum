# Public User Views

## Description

Given User from previous task, define PublicUserPick with Pick and PublicUserOmit with Omit. Each retains only id and name; derive from User.

## Requirements

- Given User from previous task, define PublicUserPick with Pick and PublicUserOmit with Omit. Each retains only id and name; derive from User.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- Select public fields or remove private ones using the same base type.

## Examples

```text
Both PublicUserPick and PublicUserOmit accept {id:1,name:"Ada"} and exclude email and isAdmin.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage3/09_utility_types.ts#L54)
- [Editable source](../../../sources/typescript-training/exercises/stage3/09_utility_types.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage3/09_utility_types.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
