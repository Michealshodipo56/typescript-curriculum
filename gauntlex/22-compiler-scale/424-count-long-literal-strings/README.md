# Count Long Literal Strings

## Description

Count long strings with an approach that scales beyond a naive non-tail recursive character scan.

## Requirements

- Count long strings with an approach that scales beyond a naive non-tail recursive character scan.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement a type `LengthOfString<S>` that calculates the length of the template string (as in [298 - Length of String](https://tsch.js.org/298)):



The type must support strings several hundred characters long (the usual recursive calculation of the string length is limited by the depth of recursive function calls in TS, that is, it supports strings up to about 45 characters long).

## Tips

- Reason about compiler instantiation depth and type widening. Prefer small bounded stages rather than assuming an arbitrarily deep recursive type will compile.

## Examples

```ts
type T0 = LengthOfString<"foo"> // 3
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00651-hard-length-of-string-2/README.md)
- [Editable source](../../../sources/type-challenges/questions/00651-hard-length-of-string-2/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00651-hard-length-of-string-2/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
