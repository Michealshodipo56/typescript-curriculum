# Count Nested Items

## Description

Flatten nested inputs and produce an object of occurrence counts, including the never input case.

## Requirements

- Flatten nested inputs and produce an object of occurrence counts, including the never input case.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

With type ``CountElementNumberToObject``, get the number of occurrences of every item from an array and return them in an object. For example:

~~~ts
type Simple1 = CountElementNumberToObject<[]> // return {}
type Simple2 = CountElementNumberToObject<[1,2,3,4,5]> 
// return {
//   1: 1,
//   2: 1,
//   3: 1,
//   4: 1,
//   5: 1
// }

type Simple3 = CountElementNumberToObject<[1,2,3,4,5,[1,2,3]]> 
// return {
//   1: 2,
//   2: 2,
//   3: 2,
//   4: 1,
//   5: 1
// }
~~~

## Tips

- Use empty, single-element and multielement tuples to reason about base cases. Identify what remains after each recursive step.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<CountElementNumberToObject<[never]>, {}>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/09989-medium-tong-ji-shu-zu-zhong-de-yuan-su-ge-shu/README.md)
- [Editable source](../../../sources/type-challenges/questions/09989-medium-tong-ji-shu-zu-zhong-de-yuan-su-ge-shu/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/09989-medium-tong-ji-shu-zu-zhong-de-yuan-su-ge-shu/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
