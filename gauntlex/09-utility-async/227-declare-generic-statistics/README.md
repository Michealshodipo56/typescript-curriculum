# Declare Generic Statistics

## Description

Type the comparator-based index and element operations and numeric average operations; preserve nullable results for empty input and reuse common function aliases.

## Requirements

- Type the comparator-based index and element operations and numeric average operations; preserve nullable results for empty input and reuse common function aliases.
- Retain the supplied fixtures, API names and behavior. Do not make a failing type pass by replacing meaningful types with `any`.
- Work in the indicated source entry point and retain its existing assertions. Use the bundled declaration fixtures where relevant.
- Modify `declarations/stats/index.d.ts`, not the bundled JavaScript implementation.

## Tips

- Keep generic element type distinct from numeric index and average results.

## Examples

```text
A string comparator applied to a string array retains string element results; an empty array may produce null.
```

## Source and scope

Adapted from TypeScript Exercises by Dulin Marat (MIT).

- [Original instructions](../../../sources/typescript-exercises/src/exercises/12/index.ts)
- [Editable source](../../../sources/typescript-exercises/src/exercises/12/declarations/stats/index.d.ts)
- [Existing check contract](../../../sources/typescript-exercises/src/exercises/12/test.ts)
- [MIT license and copyright](../../../sources/typescript-exercises/LICENSE)
