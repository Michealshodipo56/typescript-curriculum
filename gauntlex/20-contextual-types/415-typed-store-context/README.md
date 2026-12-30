# Typed Store Context

## Description

Type a store with readonly getter contexts, mutable action state, and preserved method arguments/results.

## Requirements

- Type a store with readonly getter contexts, mutable action state, and preserved method arguments/results.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Create a type-level function whose types is similar to [Pinia](https://github.com/posva/pinia) library. You don't need to implement function actually, just adding types.

### Overview

This function receive only one parameter whose type is an object. The object contains 4 properties:

- `id` - just a string (required)
- `state` - a function which will return an object as store's state (required)
- `getters` - an object with methods which is similar to Vue's computed values or Vuex's getters, and details are below (optional)
- `actions` - an object with methods which can do side effects and mutate state, and details are below (optional)

### Getters

When you define a store like this:



And you should use it like this:



instead of:



Additionally, getters can access state and/or other getters via `this`, but state is read-only.

### Actions

When you define a store like this:



Using it is just to call it:



Actions can return any value or return nothing, and it can receive any number of parameters with different types.
Parameters types and return type can't be lost, which means type-checking must be available at call side.

State can be accessed and mutated via `this`. Getters can be accessed via `this` but they're read-only.

## Tips

- Identify which values must be visible in each context and which operations must be rejected at compile time. Test assignability in both directions where required.

## Examples

```typescript
const store = defineStore({
  // ...other required fields
  getters: {
    getSomething() {
      return 'xxx'
    }
  }
})
```

```typescript
store.getSomething
```

```typescript
store.getSomething()  // error
```

```typescript
const store = defineStore({
  // ...other required fields
  actions: {
    doSideEffect() {
      this.xxx = 'xxx'
      return 'ok'
    }
  }
})
```

```typescript
const returnValue = store.doSideEffect()
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/01290-hard-pinia/README.md)
- [Editable source](../../../sources/type-challenges/questions/01290-hard-pinia/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/01290-hard-pinia/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
