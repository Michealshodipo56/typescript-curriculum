# Role-Aware Logging

## Description

Accept both User and Admin; read the occupation or role only after correctly discriminating by field presence.

## Requirements

- Accept both User and Admin; read the occupation or role only after correctly discriminating by field presence.
- Retain the supplied fixtures, API names and behavior. Do not make a failing type pass by replacing meaningful types with `any`.
- Work in the indicated source entry point and retain its existing assertions. Use the bundled declaration fixtures where relevant.

## Tips

- Property-presence checks work even before adding an explicit discriminator.

## Examples

```text
A user with occupation Developer includes Developer in its log; an admin with role Administrator includes Administrator.
```

## Source and scope

Adapted from TypeScript Exercises by Dulin Marat (MIT).

- [Original instructions](../../../sources/typescript-exercises/src/exercises/3/index.ts)
- [Editable source](../../../sources/typescript-exercises/src/exercises/3/index.ts)
- [Existing check contract](../../../sources/typescript-exercises/src/exercises/3/test.ts)
- [MIT license and copyright](../../../sources/typescript-exercises/LICENSE)
