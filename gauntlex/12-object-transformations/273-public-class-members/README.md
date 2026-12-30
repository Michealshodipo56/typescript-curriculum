# Public Class Members

## Description

Extract the public keys visible on a class instance.

## Requirements

- Extract the public keys visible on a class instance.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the generic `ClassPublicKeys<T>` which returns all public keys of a class.

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```ts
class A {
  public str: string
  protected num: number
  private bool: boolean
  getNum() {
    return Math.random()
  }
}

type publicKeys = ClassPublicKeys<A> // 'str' | 'getNum'
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/02828-hard-classpublickeys/README.md)
- [Editable source](../../../sources/type-challenges/questions/02828-hard-classpublickeys/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/02828-hard-classpublickeys/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
