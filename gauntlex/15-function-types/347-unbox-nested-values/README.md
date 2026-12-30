# Unbox Nested Values

## Description

Unbox functions, arrays, tuples, and promises; include recursion and the tested depth parameter.

## Requirements

- Unbox functions, arrays, tuples, and promises; include recursion and the tested depth parameter.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Recursive and bounded bonuses are tested. A depth of zero means unlimited unboxing.

### Contract details from the licensed source

How can we build a type that "unboxes" arrays, functions, promises, and tuples?


Bonus: Can we make it recursive?



Double Bonus: Can we control the recursion?

## Tips

- Track the parameter tuple separately from the return type. Consider which arguments remain available at each partial application.

## Examples

```typescript
Unbox<string> // string
Unbox<()=>number> // number
Unbox<boolean[]> // boolean
Unbox<Promise<boolean>> // boolean
```

```typescript
Unbox<() => () => () => () => number> // number
```

```typescript
Unbox<() => () => () => () => number, 3> // () => number
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/32427-hard-unbox/README.md)
- [Editable source](../../../sources/type-challenges/questions/32427-hard-unbox/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/32427-hard-unbox/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
