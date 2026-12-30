# Callbacks to Promises

## Description

Implement promisify to return a no-argument function that resolves successful payload or rejects Error; bonus promisifyAll maps every own request function to the corresponding promise function.

## Requirements

- Implement promisify to return a no-argument function that resolves successful payload or rejects Error; bonus promisifyAll maps every own request function to the corresponding promise function.
- Retain the supplied fixtures, API names and behavior. Do not make a failing type pass by replacing meaningful types with `any`.
- Work in the indicated source entry point and retain its existing assertions. Use the bundled declaration fixtures where relevant.
- The promisifyAll bonus additionally requires mapped object types; reference code uses any despite learner guidance. Revisit after module 12 if needed.

## Tips

- Resolve or reject based on the tagged callback response; retain each payload type independently.

## Examples

```text
await api.requestUsers() yields User[] on success; an error response rejects with an Error.
```

## Source and scope

Adapted from TypeScript Exercises by Dulin Marat (MIT).

- [Original instructions](../../../sources/typescript-exercises/src/exercises/10/index.ts)
- [Editable source](../../../sources/typescript-exercises/src/exercises/10/index.ts)
- [Existing check contract](../../../sources/typescript-exercises/src/exercises/10/test.ts)
- [MIT license and copyright](../../../sources/typescript-exercises/LICENSE)
