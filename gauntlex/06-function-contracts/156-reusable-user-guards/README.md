# Reusable User Guards

## Description

Declare isUser(person: Person): person is User and isAdmin(person: Person): person is Admin. Filter arrays and narrow logPerson accordingly.

## Requirements

- Declare isUser(person: Person): person is User and isAdmin(person: Person): person is Admin. Filter arrays and narrow logPerson accordingly.
- Retain the supplied fixtures, API names and behavior. Do not make a failing type pass by replacing meaningful types with `any`.
- Work in the indicated source entry point and retain its existing assertions. Use the bundled declaration fixtures where relevant.
- Use an explicit predicate for the historical source compiler rather than relying on modern inferred predicates.

## Tips

- A type predicate carries the narrowing into the caller.

## Examples

```text
persons.filter(isUser) must infer User[]; persons.filter(isAdmin) must infer Admin[].
```

## Source and scope

Adapted from TypeScript Exercises by Dulin Marat (MIT).

- [Original instructions](../../../sources/typescript-exercises/src/exercises/4/index.ts)
- [Editable source](../../../sources/typescript-exercises/src/exercises/4/index.ts)
- [Existing check contract](../../../sources/typescript-exercises/src/exercises/4/test.ts)
- [MIT license and copyright](../../../sources/typescript-exercises/LICENSE)
