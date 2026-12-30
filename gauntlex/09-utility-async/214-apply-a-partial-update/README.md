# Apply a Partial Update

## Description

Given User with id:number,name:string,email:string,isAdmin:boolean, derive UserUpdate using Partial<User>. Implement applyUpdate(user:User,update:UserUpdate):User returning a new merged object.

## Requirements

- Given User with id:number,name:string,email:string,isAdmin:boolean, derive UserUpdate using Partial<User>. Implement applyUpdate(user:User,update:UserUpdate):User returning a new merged object.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- An update can contain only selected fields without losing the remainder.

## Examples

```text
applyUpdate({id:1,name:"A",email:"a@example.com",isAdmin:false},{name:"B"}) returns a new user named B.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage3/09_utility_types.ts#L39)
- [Editable source](../../../sources/typescript-training/exercises/stage3/09_utility_types.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage3/09_utility_types.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
