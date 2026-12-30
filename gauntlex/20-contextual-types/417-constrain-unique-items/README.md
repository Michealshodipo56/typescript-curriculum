# Constrain Unique Items

## Description

Constrain an identity function to unique literal tuples and include the supplied element-level error diagnostics.

## Requirements

- Constrain an identity function to unique literal tuples and include the supplied element-level error diagnostics.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Element-specific error diagnostics appear as a bonus in prose but are required by supplied expected-error tests.

### Contract details from the licensed source

Some concepts in TypeScript can not be described by types, but can be expressed through type constraints. For example, you can't define a type for positive numbers, but you can check whether a number literal type is positive. One of the patterns for applying such constraints is constrained identity function (CIF). A CIF takes one parameter, infers its type, performs additional checks and returns the parameter unmodified.



Write a CIF `uniqueItems` that takes a tuple of literals and ensures that all of them are unique.
You are free to use either mutable or readonly tuples.

Bonus task: Helpful error messages instead of `not assignable to never`.
Bonus task: Only repeating tuple elements should be treated as errors, not the entire argument.

## Tips

- Identify which values must be visible in each context and which operations must be rejected at compile time. Test assignability in both directions where required.

## Examples

```ts
// Ensures `n` is a positive number
function positive<const N extends number>(n: `${N}` extends `-${string}` ? never : N) {
  return n
}

const a = positive(1) // Ok
const b = positive(-1) // Error, -1 is not assignable to never
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/30178-hard-unique-items/README.md)
- [Editable source](../../../sources/type-challenges/questions/30178-hard-unique-items/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/30178-hard-unique-items/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
