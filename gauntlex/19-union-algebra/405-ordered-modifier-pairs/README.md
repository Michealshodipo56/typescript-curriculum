# Ordered Modifier Pairs

## Description

Generate the tested two-key combinations in source priority order without reversing pairs.

## Requirements

- Generate the tested two-key combinations in source priority order without reversing pairs.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

1. Combine multiple modifier keys, but the same modifier key combination cannot appear.
2. In the `ModifierKeys` provided, the priority of the previous value is higher than the latter value; that is, `cmd ctrl` is OK, but `ctrl cmd` is not allowed.

## Tips

- Consider the empty union and a two-member union first. Distinguish ordered alternatives from the set of union members.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type ExampleCases = [
  Expect<Equal<Combs<ModifierKeys>, CaseTypeOne>>,
]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/21106-medium-zu-he-jian-lei-xing-combination-key-type/README.md)
- [Editable source](../../../sources/type-challenges/questions/21106-medium-zu-he-jian-lei-xing-combination-key-type/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/21106-medium-zu-he-jian-lei-xing-combination-key-type/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
