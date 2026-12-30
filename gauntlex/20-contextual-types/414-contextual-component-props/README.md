# Contextual Component Props

## Description

Extend Simple Vue with constructor-based props and constructor unions accessible in each context.

## Requirements

- Extend Simple Vue with constructor-based props and constructor unions accessible in each context.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

**This challenge continues from [6 - Simple Vue](https://tsch.js.org/6), you should finish that one first, and modify your code based on it to start this challenge**.

In addition to the Simple Vue, we are now having a new `props` field in the options. This is a simplified version of Vue's `props` option. Here are some of the rules.

`props` is an object containing each field as the key of the real props injected into `this`. The injected props will be accessible in all the context including `data`, `computed`, and `methods`.

A prop will be defined either by a constructor or an object with a `type` field containing constructor(s).

For example



should be inferred to `type Props = { foo: boolean }`.

When passing multiple constructors, the type should be inferred to a union.



When an empty object is passed, the key should be inferred to `any`.

For more specified cases, check out the Test Cases section.

> `required`, `default`, and array props in Vue are not considered in this challenge.

## Tips

- Identify which values must be visible in each context and which operations must be rejected at compile time. Test assignability in both directions where required.

## Examples

```js
props: {
  foo: Boolean
}
// or
props: {
  foo: { type: Boolean }
}
```

```ts
props: {
  foo: { type: [Boolean, Number, String] }
}
// -->
type Props = { foo: boolean | number | string }
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00213-hard-vue-basic-props/README.md)
- [Editable source](../../../sources/type-challenges/questions/00213-hard-vue-basic-props/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00213-hard-vue-basic-props/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
