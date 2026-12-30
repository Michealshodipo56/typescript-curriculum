# Bound the Flattening Depth

## Description

Flatten to a requested depth and stop when no further nesting remains.

## Requirements

- Flatten to a requested depth and stop when no further nesting remains.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Recursively flatten array up to depth times.


If the depth is provided, it's guaranteed to be positive integer.

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```typescript
type a = FlattenDepth<[1, 2, [3, 4], [[[5]]]], 2> // [1, 2, 3, 4, [5]]. flattern 2 times
type b = FlattenDepth<[1, 2, [3, 4], [[[5]]]]> // [1, 2, 3, 4, [[5]]]. Depth defaults to be 1
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/03243-medium-flattendepth/README.md)
- [Editable source](../../../sources/type-challenges/questions/03243-medium-flattendepth/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/03243-medium-flattendepth/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
