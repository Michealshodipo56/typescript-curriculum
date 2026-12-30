# Locate Last Match

## Description

Find the last exact match and return its index or -1.

## Requirements

- Find the last exact match and return its index or -1.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the type version of typescript
type Res1 = LastIndexOf<[1, 2, 3, 2, 1], 2> // 3
type Res2 = LastIndexOf<[0, 0, 0], 2> // -1
```

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```Array.lastIndexOf```, ```LastIndexOf<T, U>```  takes an Array ```T```, any ```U``` and returns the index of the last ```U``` in Array ```T```

For example:

```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/05317-medium-lastindexof/README.md)
- [Editable source](../../../sources/type-challenges/questions/05317-medium-lastindexof/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/05317-medium-lastindexof/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
