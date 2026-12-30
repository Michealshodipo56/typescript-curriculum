# Distinct Nested Object Identity

## Description

Distinguish nested structurally equal objects with type identity markers while preserving required assignability.

## Requirements

- Distinguish nested structurally equal objects with type identity markers while preserving required assignability.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

TypeScript has structural type system, but sometimes you want a function to accept only some previously well-defined unique objects (as in the nominal type system), and not any objects that have the required fields.

Create a type that takes an object and makes it and all deeply nested objects in it unique, while preserving the string and numeric keys of all objects, and the values of all properties on these keys.

The original type and the resulting unique type must be mutually assignable, but not identical. 

For example,

## Tips

- Identify which values must be visible in each context and which operations must be rejected at compile time. Test assignability in both directions where required.

## Examples

```ts
import { Equal } from "@type-challenges/utils"

type Foo = { foo: 2; bar: { 0: 1 }; baz: { 0: 1 } }

type UniqFoo = DeepObjectToUniq<Foo>

declare let foo: Foo
declare let uniqFoo: UniqFoo

uniqFoo = foo // ok
foo = uniqFoo // ok

type T0 = Equal<UniqFoo, Foo> // false
type T1 = UniqFoo["foo"] // 2
type T2 = Equal<UniqFoo["bar"], UniqFoo["baz"]> // false
type T3 = UniqFoo["bar"][0] // 1
type T4 = Equal<keyof Foo & string, keyof UniqFoo & string> // true
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00553-hard-deep-object-to-unique/README.md)
- [Editable source](../../../sources/type-challenges/questions/00553-hard-deep-object-to-unique/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00553-hard-deep-object-to-unique/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
