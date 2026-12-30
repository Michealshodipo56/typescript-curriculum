# Member Card

## Description

Declare user with an inline type requiring exactly id: number, name: string, and isActive: boolean. Initialize all fields.

## Requirements

- Declare user with an inline type requiring exactly id: number, name: string, and isActive: boolean. Initialize all fields.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- An inline object shape specifies required properties and their types.

## Examples

```text
user = {id: 1, name: "Ada", isActive: true}; user.id has type number.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage1/01_basics.ts#L40)
- [Editable source](../../../sources/typescript-training/exercises/stage1/01_basics.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage1/01_basics.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
