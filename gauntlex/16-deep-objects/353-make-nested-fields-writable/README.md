# Make Nested Fields Writable

## Description

Remove readonly recursively, including nested tuples, while preserving callable values.

## Requirements

- Remove readonly recursively, including nested tuples, while preserving callable values.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Tests include arrays, tuples and functions; recursive object-only handling is insufficient.

### Contract details from the licensed source

Implement a generic DeepMutable<T> which make every parameter of an object - and its sub-objects recursively - mutable.

For example



You can assume that we are only dealing with Objects in this challenge. Arrays, Functions, Classes and so on do not need to be taken into consideration. However, you can still challenge yourself by covering as many different cases as possible.

## Tips

- Distinguish leaf values from recursive objects, tuples and arrays. Decide what happens when the requested path is absent.

## Examples

```ts
type X = {
  readonly a: () => 1
  readonly b: string
  readonly c: {
    readonly d: boolean
    readonly e: {
      readonly g: {
        readonly h: {
          readonly i: true
          readonly j: "s"
        }
        readonly k: "hello"
      }
    }
  }
}

type Expected = {
  a: () => 1
  b: string
  c: {
    d: boolean
    e: {
      g: {
        h: {
          i: true
          j: "s"
        }
        k: "hello"
      }
    }
  }
}

type Todo = DeepMutable<X> // should be same as `Expected`
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/17973-medium-deepmutable/README.md)
- [Editable source](../../../sources/type-challenges/questions/17973-medium-deepmutable/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/17973-medium-deepmutable/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
