# Reverse Function Parameters

## Description

Reverse function parameters while preserving the result type and rejecting non-functions.

## Requirements

- Reverse function parameters while preserving the result type and rejecting non-functions.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the type version of lodash's FlipArguments<T>typescript
type Flipped = FlipArguments<(arg0: string, arg1: number, arg2: boolean) => void> 
// (arg0: boolean, arg1: number, arg2: string) => void
```

## Tips

- Track the parameter tuple separately from the return type. Consider which arguments remain available at each partial application.

## Examples

```_.flip```.

Type ```

``` requires function type ```T``` and returns a new function type which has the same return type of T but reversed parameters.

For example:

```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/03196-medium-flip-arguments/README.md)
- [Editable source](../../../sources/type-challenges/questions/03196-medium-flip-arguments/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/03196-medium-flip-arguments/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
