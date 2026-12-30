# Partial Search Criteria

## Description

Filter a Person array to User results matching all supplied User criteria; permit any subset except the type discriminator. Preserve input order.

## Requirements

- Filter a Person array to User results matching all supplied User criteria; permit any subset except the type discriminator. Preserve input order.
- Retain the supplied fixtures, API names and behavior. Do not make a failing type pass by replacing meaningful types with `any`.
- Work in the indicated source entry point and retain its existing assertions. Use the bundled declaration fixtures where relevant.

## Tips

- Derive a partial field selection instead of manually repeating each field.

## Examples

```text
filterUsers(persons, {age:25}) returns only users aged 25; filterUsers(persons,{}) returns all users.
```

## Source and scope

Adapted from TypeScript Exercises by Dulin Marat (MIT).

- [Original instructions](../../../sources/typescript-exercises/src/exercises/5/index.ts)
- [Editable source](../../../sources/typescript-exercises/src/exercises/5/index.ts)
- [Existing check contract](../../../sources/typescript-exercises/src/exercises/5/test.ts)
- [MIT license and copyright](../../../sources/typescript-exercises/LICENSE)
