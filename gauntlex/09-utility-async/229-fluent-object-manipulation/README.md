# Fluent Object Manipulation

## Description

Type ObjectManipulator so set adds or replaces a key, get follows its specific value type, delete removes the key from the result, and getObject preserves the accumulated shape.

## Requirements

- Type ObjectManipulator so set adds or replaces a key, get follows its specific value type, delete removes the key from the result, and getObject preserves the accumulated shape.
- Retain the supplied fixtures, API names and behavior. Do not make a failing type pass by replacing meaningful types with `any`.
- Work in the indicated source entry point and retain its existing assertions. Use the bundled declaration fixtures where relevant.
- The reference uses intersection for updates; a conflicting existing-key replacement can become never although runtime spread overwrites it. Tests add fresh keys. This task precedes E14.

## Tips

- Each operation returns an instance with an updated generic shape; replacing a property must not intersect incompatible old and new types.

## Examples

```text
new ObjectManipulator({}).set('x',123).set('y','hello').getObject() → {x:123,y:"hello"}, typed {x:number;y:string}.
```

## Source and scope

Adapted from TypeScript Exercises by Dulin Marat (MIT).

- [Original instructions](../../../sources/typescript-exercises/src/exercises/15/index.ts)
- [Editable source](../../../sources/typescript-exercises/src/exercises/15/index.ts)
- [Existing check contract](../../../sources/typescript-exercises/src/exercises/15/test.ts)
- [MIT license and copyright](../../../sources/typescript-exercises/LICENSE)
