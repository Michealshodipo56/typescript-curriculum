# Type a Composable Utility Library

## Description

Type map, filter, reduce, add, subtract, prop and pipe for direct and curried calls, including empty calls. Preserve input/output types through at least five composed stages. Existing prop mismatch must be resolved during integration without hiding it with a cast.

## Requirements

- Type map, filter, reduce, add, subtract, prop and pipe for direct and curried calls, including empty calls. Preserve input/output types through at least five composed stages. Existing prop mismatch must be resolved during integration without hiding it with a cast.
- Retain the supplied fixtures, API names and behavior. Do not make a failing type pass by replacing meaningful types with `any`.
- Work in the indicated source entry point and retain its existing assertions. Use the bundled declaration fixtures where relevant.
- Supplied prop runtime is object-first, but tests and reference signature are key-first. The cast hides a runtime mismatch. Pipe asks for at least five stages; supplied tests cover at most three.

## Tips

- Overloads can represent partially supplied arguments; every pipe stage's output must match the next input.

## Examples

```text
filter(Boolean,[0,1,2]) → [1,2] typed number[]; map(String,[1,2]) → ["1","2"] typed string[].
```

## Source and scope

Adapted from TypeScript Exercises by Dulin Marat (MIT).

- [Original instructions](../../../sources/typescript-exercises/src/exercises/14/index.ts)
- [Editable source](../../../sources/typescript-exercises/src/exercises/14/index.ts)
- [Existing check contract](../../../sources/typescript-exercises/src/exercises/14/test.ts)
- [MIT license and copyright](../../../sources/typescript-exercises/LICENSE)
