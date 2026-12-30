# Scale Literal String Length

## Description

Scale string-length computation to the supplied multi-million-character generated cases.

## Requirements

- Scale string-length computation to the supplied multi-million-character generated cases.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Generated long-string fixtures reach approximately 8.4 million characters; this is a scaling capstone, not ordinary character recursion.

### Contract details from the licensed source

Implement a type `LengthOfString<S>` just like `Array#length`:

Differing to two previous challenges about strings' length, this times the type must support strings about $10^6$ characters long, which makes it more challenging.

## Tips

- Reason about compiler instantiation depth and type widening. Prefer small bounded stages rather than assuming an arbitrarily deep recursive type will compile.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<LengthOfString<Gened<'0000000'>>, 0>>,
  Expect<Equal<LengthOfString<Gened<'0000001'>>, 1>>,
  Expect<Equal<LengthOfString<Gened<'0000002'>>, 2>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/31824-hard-length-of-string-3/README.md)
- [Editable source](../../../sources/type-challenges/questions/31824-hard-length-of-string-3/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/31824-hard-length-of-string-3/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
