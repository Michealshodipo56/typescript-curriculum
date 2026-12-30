# Power User Composition

## Description

Create PowerUser from the fields of User and Admin without rewriting their members; replace both original incompatible discriminants with 'powerUser'.

## Requirements

- Create PowerUser from the fields of User and Admin without rewriting their members; replace both original incompatible discriminants with 'powerUser'.
- Retain the supplied fixtures, API names and behavior. Do not make a failing type pass by replacing meaningful types with `any`.
- Work in the indicated source entry point and retain its existing assertions. Use the bundled declaration fixtures where relevant.
- Replace the discriminant using Omit and intersection; this is placed before the dependent overload exercise.

## Tips

- Remove the incompatible fields before intersecting the structures.

## Examples

```text
A PowerUser contains name, age, occupation and role with type: "powerUser".
```

## Source and scope

Adapted from TypeScript Exercises by Dulin Marat (MIT).

- [Original instructions](../../../sources/typescript-exercises/src/exercises/8/index.ts)
- [Editable source](../../../sources/typescript-exercises/src/exercises/8/index.ts)
- [Existing check contract](../../../sources/typescript-exercises/src/exercises/8/test.ts)
- [MIT license and copyright](../../../sources/typescript-exercises/LICENSE)
