# Infer Element Type

## Description

Implement ElementType<T> returning array element type, or never for non-arrays; use infer and do not return any.

## Requirements

- Implement ElementType<T> returning array element type, or never for non-arrays; use infer and do not return any.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- Use inference to capture the type inside an array shape.

## Examples

```text
ElementType<number[]> resolves to number; ElementType<string> resolves to never.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage3/11_mapped_conditional.ts#L56)
- [Editable source](../../../sources/typescript-training/exercises/stage3/11_mapped_conditional.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage3/11_mapped_conditional.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
