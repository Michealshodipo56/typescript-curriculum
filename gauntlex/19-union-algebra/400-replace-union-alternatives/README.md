# Replace Union Alternatives

## Description

Apply an ordered list of type replacements to an input union.

## Requirements

- Apply an ordered list of type replacements to an input union.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Given an `union of types` and `array of type pairs` to replace (`[[string, number], [Date, null]]`), return a new union replaced with the `type pairs`.

## Tips

- Consider the empty union and a two-member union first. Distinguish ordered alternatives from the set of union members.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<UnionReplace<number | string, [[string, null]]>, number | null>>,
  Expect<Equal<UnionReplace<number | string, [[string, null], [Date, Function]]>, number | null>>,
  Expect<Equal<UnionReplace<Function | Date | object, [[Date, string], [Function, undefined]]>, undefined | string | object>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/13580-hard-replace-union/README.md)
- [Editable source](../../../sources/type-challenges/questions/13580-hard-replace-union/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/13580-hard-replace-union/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
