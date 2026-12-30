# Widen Literal Leaves

## Description

Widen literal leaves into primitive types while preserving array structure and handling functions as specified.

## Requirements

- Widen literal leaves into primitive types while preserving array structure and handling functions as specified.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Functions become Function; readonly tuple structure matters.

### Contract details from the licensed source

Convert a property of type literal (label type) to a primitive type.

For example

## Tips

- Distinguish leaf values from recursive objects, tuples and arrays. Decide what happens when the requested path is absent.

## Examples

```typescript
type X = {
  name: 'Tom',
  age: 30,
  married: false,
  addr: {
    home: '123456',
    phone: '13111111111'
  }
}

type Expected = {
  name: string,
  age: number,
  married: boolean,
  addr: {
    home: string,
    phone: string
  }
}
type Todo = ToPrimitive<X> // should be same as `Expected`
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/16259-medium-to-primitive/README.md)
- [Editable source](../../../sources/type-challenges/questions/16259-medium-to-primitive/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/16259-medium-to-primitive/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
