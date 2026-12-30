# Select Nested Paths

## Description

Pick several nested paths and combine the resulting object fragments.

## Requirements

- Pick several nested paths and combine the resulting object fragments.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement a type DeepPick, that extends Utility types `Pick`.
A type takes two arguments.

## Tips

- Distinguish leaf values from recursive objects, tuples and arrays. Decide what happens when the requested path is absent.

## Examples

```ts
type obj = {
  name: 'hoge', 
  age: 20,
  friend: {
    name: 'fuga',
    age: 30,
    family: {
      name: 'baz',  
      age: 1 
    }
  }
}

type T1 = DeepPick<obj, 'name'>   // { name : 'hoge' }
type T2 = DeepPick<obj, 'name' | 'friend.name'>  // { name : 'hoge' } & { friend: { name: 'fuga' }}
type T3 = DeepPick<obj, 'name' | 'friend.name' |  'friend.family.name'>  // { name : 'hoge' } &  { friend: { name: 'fuga' }} & { friend: { family: { name: 'baz' }}}

```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00956-hard-deeppick/README.md)
- [Editable source](../../../sources/type-challenges/questions/00956-hard-deeppick/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00956-hard-deeppick/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
