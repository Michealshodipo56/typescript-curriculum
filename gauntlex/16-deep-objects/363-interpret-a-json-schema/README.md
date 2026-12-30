# Interpret a JSON Schema

## Description

Translate primitive, enum, array, object, and required-field schemas into TypeScript; retain the upstream additional schema features as extensions.

## Requirements

- Translate primitive, enum, array, object, and required-field schemas into TypeScript; retain the upstream additional schema features as extensions.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Do not claim full JSON Schema support from this limited task and test suite.

### Contract details from the licensed source

Implement the generic type JSONSchema2TS which will return the TypeScript type corresponding to the given JSON schema.

Additional challenges to handle:
* additionalProperties
* oneOf, anyOf, allOf
* minLength and maxLength

## Tips

- Distinguish leaf values from recursive objects, tuples and arrays. Decide what happens when the requested path is absent.

## Examples

The following are illustrative compile-time cases from the supplied assertion file. Names of helper fixtures and assertion utilities are defined there. They are not implementation code.

```ts
type Result1 = Expect<Equal<Type1, Expected1>>
type Result2 = Expect<Equal<Type2, Expected2>>
type Result3 = Expect<Equal<Type3, Expected3>>
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/26401-medium-json-schema-to-typescript/README.md)
- [Editable source](../../../sources/type-challenges/questions/26401-medium-json-schema-to-typescript/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/26401-medium-json-schema-to-typescript/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
