# Slice a Tuple

## Description

Slice a tuple with optional start/end arguments, negative indices, and invalid or out-of-range intervals.

## Requirements

- Slice a tuple with optional start/end arguments, negative indices, and invalid or out-of-range intervals.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Tests omit bounds although the starter makes them look required; handle defaults and negative indices.

### Contract details from the licensed source

Implement the JavaScript `Array.slice` function in the type system. `Slice<Arr, Start, End>` takes the three argument. The output should be a subarray of `Arr` from index `Start` to `End`. Indexes with negative numbers should be counted from reversely.

For example

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

```ts
type Arr = [1, 2, 3, 4, 5]
type Result = Slice<Arr, 2, 4> // expected to be [3, 4]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00216-extreme-slice/README.md)
- [Editable source](../../../sources/type-challenges/questions/00216-extreme-slice/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00216-extreme-slice/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
