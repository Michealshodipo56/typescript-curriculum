# Curried Literal Join

## Description

Infer an exact string-literal result from a curried join function.

## Requirements

- Infer an exact string-literal result from a curried join function.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Create a type-safe string join utility which can be used like so:



Or alternatively:


When we pass an empty delimiter (i.e '') to join, we should concat the strings as they are, i.e: 


When only one item is passed, we should get back the original item (without any delimiter added):

## Tips

- Track the parameter tuple separately from the return type. Consider which arguments remain available at each partial application.

## Examples

```ts
const hyphenJoiner = join('-')
const result = hyphenJoiner('a', 'b', 'c'); // = 'a-b-c'
```

```ts
join('#')('a', 'b', 'c') // = 'a#b#c'
```

```ts
join('')('a', 'b', 'c') // = 'abc'
```

```ts
join('-')('a') // = 'a'
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/00847-hard-string-join/README.md)
- [Editable source](../../../sources/type-challenges/questions/00847-hard-string-join/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/00847-hard-string-join/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
