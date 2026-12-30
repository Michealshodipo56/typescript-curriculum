# Detect Repeated Characters

## Description

Detect repeated characters with accumulated state.

## Requirements

- Detect repeated characters with accumulated state.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement type ts
type CheckRepeatedChars<'abc'>   // false
type CheckRepeatedChars<'aba'>   // true
```

## Tips

- Write out a small accepted input and an invalid input, showing each token boundary. Identify how to stop recursion on empty input.

## Examples

```CheckRepeatedChars<S>``` which will return whether type ```S``` contains duplicated chars? 

For example:

```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/09142-medium-checkrepeatedchars/README.md)
- [Editable source](../../../sources/type-challenges/questions/09142-medium-checkrepeatedchars/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/09142-medium-checkrepeatedchars/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
