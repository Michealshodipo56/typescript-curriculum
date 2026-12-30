# Dependent Person Filtering

## Description

Overload filterPersons so 'user' accepts partial User fields and returns User[], and 'admin' accepts partial Admin fields and returns Admin[]; reject type in criteria. Add typed getObjectKeys bonus.

## Requirements

- Overload filterPersons so 'user' accepts partial User fields and returns User[], and 'admin' accepts partial Admin fields and returns Admin[]; reject type in criteria. Add typed getObjectKeys bonus.
- Retain the supplied fixtures, API names and behavior. Do not make a failing type pass by replacing meaningful types with `any`.
- Work in the indicated source entry point and retain its existing assertions. Use the bundled declaration fixtures where relevant.
- Overloads preserve the dependent user/admin result; supplied tests do not exhaustively reject invalid calls.

## Tips

- Connect the discriminator, criteria and return type in each overload.

## Examples

```text
filterPersons(persons,'user',{occupation:'Developer'}) is User[]; filterPersons(persons,'admin',{role:'Administrator'}) is Admin[].
```

## Source and scope

Adapted from TypeScript Exercises by Dulin Marat (MIT).

- [Original instructions](../../../sources/typescript-exercises/src/exercises/6/index.ts)
- [Editable source](../../../sources/typescript-exercises/src/exercises/6/index.ts)
- [Existing check contract](../../../sources/typescript-exercises/src/exercises/6/test.ts)
- [MIT license and copyright](../../../sources/typescript-exercises/LICENSE)
