# Fish Type Predicate

## Description

Given Fish={kind:'fish';swim:()=>void} and Bird={kind:'bird';fly:()=>void}, implement isFish(pet:Fish | Bird): pet is Fish; use the kind field.

## Requirements

- Given Fish={kind:'fish';swim:()=>void} and Bird={kind:'bird';fly:()=>void}, implement isFish(pet:Fish | Bird): pet is Fish; use the kind field.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- The discriminator identifies which member the value belongs to.

## Examples

```text
isFish({kind:"fish",swim(){}}) → true; after narrowing, swim is callable.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage3/10_type_guards.ts#L36)
- [Editable source](../../../sources/typescript-training/exercises/stage3/10_type_guards.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage3/10_type_guards.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
