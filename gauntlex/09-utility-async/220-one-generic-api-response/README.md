# One Generic API Response

## Description

Replace duplicated response types with a generic ApiResponse<T> preserving success data and error branches; use it in each request callback.

## Requirements

- Replace duplicated response types with a generic ApiResponse<T> preserving success data and error branches; use it in each request callback.
- Retain the supplied fixtures, API names and behavior. Do not make a failing type pass by replacing meaningful types with `any`.
- Work in the indicated source entry point and retain its existing assertions. Use the bundled declaration fixtures where relevant.

## Tips

- A generic captures varying payloads without duplicating the common status shape.

## Examples

```text
ApiResponse<number> accepts a success with numeric data, but not string data. Error responses retain their string error field.
```

## Source and scope

Adapted from TypeScript Exercises by Dulin Marat (MIT).

- [Original instructions](../../../sources/typescript-exercises/src/exercises/9/index.ts)
- [Editable source](../../../sources/typescript-exercises/src/exercises/9/index.ts)
- [Existing check contract](../../../sources/typescript-exercises/src/exercises/9/test.ts)
- [MIT license and copyright](../../../sources/typescript-exercises/LICENSE)
