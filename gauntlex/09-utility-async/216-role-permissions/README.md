# Role Permissions

## Description

Define Role literals admin, editor, viewer. Define RolePermissions with Record mapping every role to string[]. Set defaultPermissions admin=[read,write,delete], editor=[read,write], viewer=[read].

## Requirements

- Define Role literals admin, editor, viewer. Define RolePermissions with Record mapping every role to string[]. Set defaultPermissions admin=[read,write,delete], editor=[read,write], viewer=[read].
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- Record connects the allowed keys to a uniform value type.

## Examples

```text
defaultPermissions.viewer is ["read"]; every Role is a required key.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage3/09_utility_types.ts#L67)
- [Editable source](../../../sources/typescript-training/exercises/stage3/09_utility_types.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage3/09_utility_types.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
