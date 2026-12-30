# Swap a Generic Pair

## Description

Accept unrelated input types and return a two-element tuple in reverse order, retaining the precise corresponding types.

## Requirements

- Accept unrelated input types and return a two-element tuple in reverse order, retaining the precise corresponding types.
- Retain the supplied fixtures, API names and behavior. Do not make a failing type pass by replacing meaningful types with `any`.
- Work in the indicated source entry point and retain its existing assertions. Use the bundled declaration fixtures where relevant.
- Generic tuple preservation is simpler than E06 overloads, so it comes first.

## Tips

- Use two independent type parameters and a tuple return type.

## Examples

```text
swap(123,"hello") → ["hello",123], typed [string,number].
```

## Source and scope

Adapted from TypeScript Exercises by Dulin Marat (MIT).

- [Original instructions](../../../sources/typescript-exercises/src/exercises/7/index.ts)
- [Editable source](../../../sources/typescript-exercises/src/exercises/7/index.ts)
- [Existing check contract](../../../sources/typescript-exercises/src/exercises/7/test.ts)
- [MIT license and copyright](../../../sources/typescript-exercises/LICENSE)
