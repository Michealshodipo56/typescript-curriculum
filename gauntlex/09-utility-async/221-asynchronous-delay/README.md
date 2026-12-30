# Asynchronous Delay

## Description

Implement delay(ms: number): Promise<void> for nonnegative milliseconds. Resolve after setTimeout completes; no resolved data is needed.

## Requirements

- Implement delay(ms: number): Promise<void> for nonnegative milliseconds. Resolve after setTimeout completes; no resolved data is needed.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- A Promise<void> signals completion rather than returning data.

## Examples

```text
await delay(0) resolves with undefined after scheduling the timeout.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage3/12_async.ts#L25)
- [Editable source](../../../sources/typescript-training/exercises/stage3/12_async.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage3/12_async.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
