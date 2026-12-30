# Recognize Fixed String Literals

## Description

Recognize a single fixed string literal and reject broad strings, never, unions, and unresolved template placeholders.

## Requirements

- Recognize a single fixed string literal and reject broad strings, never, unions, and unresolved template placeholders.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Reject broad/open template patterns and unions, while accepting fixed boolean/null/undefined textual literals.

### Contract details from the licensed source

Sometimes you may want to determine whether a string literal is a definite type. For example, when you want to check whether the type specified as a class identifier is a fixed string literal type.



Since it must be fixed, the following types must be determined as false.

* never type
* Union of string literal types
* Template literal types with embedded string, number, bigint, boolean

Determine whether the given type S is a definite string literal type.

## Tips

- Reason about compiler instantiation depth and type widening. Prefer small bounded stages rather than assuming an arbitrarily deep recursive type will compile.

## Examples

```typescript
type Action<ID extends string> = { readonly id: ID };
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/30970-medium-shitariteraru/README.md)
- [Editable source](../../../sources/type-challenges/questions/30970-medium-shitariteraru/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/30970-medium-shitariteraru/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
