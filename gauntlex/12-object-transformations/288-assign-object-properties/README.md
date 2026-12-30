# Assign Object Properties

## Description

Apply ordered Object.assign-style overwrites from a source tuple and ignore non-object sources as tested.

## Requirements

- Apply ordered Object.assign-style overwrites from a source tuple and ignore non-object sources as tested.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Later object values overwrite earlier ones; non-object sources are ignored.

### Contract details from the licensed source

You have a target object and a source array of objects. You need to copy property from source to target, if it has the same property as the source, you should always keep the source property, and drop the target property. (Inspired by the `Object.assign` API)

### example

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```ts
type Target = {
  a: 'a'
}

type Origin1 = {
  b: 'b'
}

// type Result = Assign<Target, [Origin1]>
type Result = {
  a: 'a'
  b: 'b'
}
```

```ts
type Target = {
  a: 'a'
  d: { 
    hi: 'hi'
  }
}

type Origin1 = {
  a: 'a1',
  b: 'b'
}


type Origin2 = {
  b: 'b2',
  c: 'c'
}

type Answer = {
   a: 'a1',
   b: 'b2',
   c: 'c'
   d: { 
      hi: 'hi'
  }
}
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/09160-hard-assign/README.md)
- [Editable source](../../../sources/type-challenges/questions/09160-hard-assign/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/09160-hard-assign/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
