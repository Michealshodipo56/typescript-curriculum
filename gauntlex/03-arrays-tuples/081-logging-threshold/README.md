# Logging Threshold

## Description

Declare a numeric LogLevel enum with Debug, Info, Warn, Error in order starting at 0. Implement shouldLog(level: LogLevel, minimum: LogLevel): boolean, returning true when level is at least minimum.

## Requirements

- Declare a numeric LogLevel enum with Debug, Info, Warn, Error in order starting at 0. Implement shouldLog(level: LogLevel, minimum: LogLevel): boolean, returning true when level is at least minimum.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- The numeric enum ordering represents increasing severity.

## Examples

```text
shouldLog(LogLevel.Warn, LogLevel.Info) → true; shouldLog(LogLevel.Debug, LogLevel.Warn) → false.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage1/04_tuples_enums_const.ts#L63)
- [Editable source](../../../sources/typescript-training/exercises/stage1/04_tuples_enums_const.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage1/04_tuples_enums_const.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
