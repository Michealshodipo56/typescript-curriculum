# Parse Printf Controls

## Description

Parse recognized printf controls into a tuple and skip escaped percent signs.

## Requirements

- Parse recognized printf controls into a tuple and skip escaped percent signs.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

There is a function in C language: `printf`. This function allows us to print something with formatting. Like this:



This challenge requires you to parse the input string and extract the format placeholders like `%d` and `%f`. For example, if the input string is `"The result is %d."`, the parsed result is a tuple `['dec']`.

Here is the mapping:

## Tips

- Write out a small accepted input and an invalid input, showing each token boundary. Identify how to stop recursion on empty input.

## Examples

```c
printf("The result is %d.", 42);
```

```typescript
type ControlsMap = {
  c: 'char',
  s: 'string',
  d: 'dec',
  o: 'oct',
  h: 'hex',
  f: 'float',
  p: 'pointer',
}
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00147-hard-c-printf-parser/README.md)
- [Editable source](../../../sources/type-challenges/questions/00147-hard-c-printf-parser/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00147-hard-c-printf-parser/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
