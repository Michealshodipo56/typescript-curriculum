# Merge Object Collection

## Description

Merge multiple objects by unioning overlapping property values, rather than overwriting them.

## Requirements

- Merge multiple objects by unioning overlapping property values, rather than overwriting them.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Overlapping keys accumulate value unions. Assign below instead uses last-write precedence.

### Contract details from the licensed source

Merge variadic number of types into a new type. If the keys overlap, its values should be merged into an union.

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```ts
type Foo = { a: 1; b: 2 }
type Bar = { a: 2 }
type Baz = { c: 3 }

type Result = MergeAll<[Foo, Bar, Baz]> // expected to be { a: 1 | 2; b: 2; c: 3 }
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/27932-medium-mergeall/README.md)
- [Editable source](../../../sources/type-challenges/questions/27932-medium-mergeall/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/27932-medium-mergeall/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
