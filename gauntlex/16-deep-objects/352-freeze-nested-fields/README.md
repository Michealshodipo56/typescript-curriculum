# Freeze Nested Fields

## Description

Make nested properties and tuples readonly while preserving functions and object-union behavior in the tests.

## Requirements

- Make nested properties and tuples readonly while preserving functions and object-union behavior in the tests.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Tests include arrays, tuples and functions even where the prose downplays them.

### Contract details from the licensed source

Implement a generic `DeepReadonly<T>` which make every parameter of an object - and its sub-objects recursively - readonly.

You can assume that we are only dealing with Objects in this challenge. Arrays, Functions, Classes and so on do not need to be taken into consideration. However, you can still challenge yourself by covering as many different cases as possible.

## Tips

- Distinguish leaf values from recursive objects, tuples and arrays. Decide what happens when the requested path is absent.

## Examples

```ts
type X = { 
  x: { 
    a: 1
    b: 'hi'
  }
  y: 'hey'
}

type Expected = { 
  readonly x: { 
    readonly a: 1
    readonly b: 'hi'
  }
  readonly y: 'hey' 
}

type Todo = DeepReadonly<X> // should be same as `Expected`
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00009-medium-deep-readonly/README.md)
- [Editable source](../../../sources/type-challenges/questions/00009-medium-deep-readonly/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00009-medium-deep-readonly/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
