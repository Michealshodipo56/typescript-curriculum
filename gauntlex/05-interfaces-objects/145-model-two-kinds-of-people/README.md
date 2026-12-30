# Model Two Kinds of People

## Description

Define Person as User | Admin; type persons and logPerson with that union while retaining each existing subtype.

## Requirements

- Define Person as User | Admin; type persons and logPerson with that union while retaining each existing subtype.
- Retain the supplied fixtures, API names and behavior. Do not make a failing type pass by replacing meaningful types with `any`.
- Work in the indicated source entry point and retain its existing assertions. Use the bundled declaration fixtures where relevant.

## Tips

- Only fields shared by both variants can be read without narrowing.

## Examples

```text
{name:"Ada",age:25,occupation:"Developer"} and {name:"Ben",age:32,role:"Admin"} are distinct members.
```

## Source and scope

Adapted from TypeScript Exercises by Dulin Marat (MIT).

- [Original instructions](../../../sources/typescript-exercises/src/exercises/2/index.ts)
- [Editable source](../../../sources/typescript-exercises/src/exercises/2/index.ts)
- [Existing check contract](../../../sources/typescript-exercises/src/exercises/2/test.ts)
- [MIT license and copyright](../../../sources/typescript-exercises/LICENSE)
