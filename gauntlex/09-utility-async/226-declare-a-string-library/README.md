# Declare a String Library

## Description

Describe the bundled str-utils exports based on the implementation and provided README. Use a shared type alias for functions accepting and returning strings.

## Requirements

- Describe the bundled str-utils exports based on the implementation and provided README. Use a shared type alias for functions accepting and returning strings.
- Retain the supplied fixtures, API names and behavior. Do not make a failing type pass by replacing meaningful types with `any`.
- Work in the indicated source entry point and retain its existing assertions. Use the bundled declaration fixtures where relevant.
- Modify `declarations/str-utils/index.d.ts`, not the bundled JavaScript implementation.

## Tips

- Read actual JavaScript behavior before choosing declarations.

## Examples

```text
Each string transformation export accepts string and returns string; an argument of number must fail type checking.
```

## Source and scope

Adapted from TypeScript Exercises by Dulin Marat (MIT).

- [Original instructions](../../../sources/typescript-exercises/src/exercises/11/index.ts)
- [Editable source](../../../sources/typescript-exercises/src/exercises/11/declarations/str-utils/index.d.ts)
- [Existing check contract](../../../sources/typescript-exercises/src/exercises/11/test.ts)
- [MIT license and copyright](../../../sources/typescript-exercises/LICENSE)
