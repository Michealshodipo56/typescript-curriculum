# Tuple Size

## Description

Read a readonly tuple's literal length and reject unsupported inputs.

## Requirements

- Read a readonly tuple's literal length and reject unsupported inputs.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

For given a tuple, you need create a generic `Length`, pick the length of the tuple

## Tips

- Work out a small input using its exact literal types. Consider constraints before selecting or transforming members.

## Examples

```ts
type tesla = ['tesla', 'model 3', 'model X', 'model Y']
type spaceX = ['FALCON 9', 'FALCON HEAVY', 'DRAGON', 'STARSHIP', 'HUMAN SPACEFLIGHT']

type teslaLength = Length<tesla>  // expected 4
type spaceXLength = Length<spaceX> // expected 5
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00018-easy-tuple-length/README.md)
- [Editable source](../../../sources/type-challenges/questions/00018-easy-tuple-length/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00018-easy-tuple-length/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
