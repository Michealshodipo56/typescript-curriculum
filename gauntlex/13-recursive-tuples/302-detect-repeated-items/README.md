# Detect Repeated Items

## Description

Detect repeated tuple members using exact equality; do not confuse a literal with its primitive supertype.

## Requirements

- Detect repeated tuple members using exact equality; do not confuse a literal with its primitive supertype.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement type `CheckRepeatedChars<T>` which will return whether type `T` contains duplicated member

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```ts
type CheckRepeatedTuple<[1, 2, 3]>   // false
type CheckRepeatedTuple<[1, 2, 1]>   // true
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/27958-medium-checkrepeatedtuple/README.md)
- [Editable source](../../../sources/type-challenges/questions/27958-medium-checkrepeatedtuple/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/27958-medium-checkrepeatedtuple/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
