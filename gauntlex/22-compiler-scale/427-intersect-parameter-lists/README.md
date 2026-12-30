# Intersect Parameter Lists

## Description

Intersect parameter tuples while retaining optional positions, variadic tails, and the longer input's remaining parameters.

## Requirements

- Intersect parameter tuples while retaining optional positions, variadic tails, and the longer input's remaining parameters.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Optional and variadic parameters plus unmatched trailing positions make this substantially harder than Zip.

### Contract details from the licensed source

Given two parameter arrays, compute a third tuple representing the type of args required to satisfy both of the original tuples.

Your solution should correctly handle fixed and non-fixed length arrays, optional elements and variadic elements. For example:

## Tips

- Reason about compiler instantiation depth and type widening. Prefer small bounded stages rather than assuming an arbitrarily deep recursive type will compile.

## Examples

```ts
type Result = IntersectParameters<
	[{ a: 0 }, { b: 1 }?, { c: 2 }?, ...{ d: 3 }[]],
	[{ e: 4 }?, { f: 5 }?, ...{ g: 6 }[]]
>

type Expected = [
	{
		a: 0
		e: 4
	},
	{
		b: 1
		f: 5
	}?,
	{
		c: 2
		g: 6
	}?,
	...{
		d: 3
		g: 6
	}[]
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/31997-extreme-parameter-intersection/README.md)
- [Editable source](../../../sources/type-challenges/questions/31997-extreme-parameter-intersection/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/31997-extreme-parameter-intersection/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
