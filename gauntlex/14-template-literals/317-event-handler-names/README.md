# Event Handler Names

## Description

Implement EventName<T extends string> producing on followed by the input literal with its initial character capitalized.

## Requirements

- Implement EventName<T extends string> producing on followed by the input literal with its initial character capitalized.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.
- Called a bonus, but its assertions are included in the file and must pass.

## Tips

- Template literal types can transform compile-time strings.

## Examples

```text
EventName<"click"> resolves to "onClick".
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage3/11_mapped_conditional.ts#L70)
- [Editable source](../../../sources/typescript-training/exercises/stage3/11_mapped_conditional.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage3/11_mapped_conditional.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
