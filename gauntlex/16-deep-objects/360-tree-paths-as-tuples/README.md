# Tree Paths as Tuples

## Description

Represent valid tree paths as tuples of keys rather than dotted strings.

## Requirements

- Represent valid tree paths as tuples of keys rather than dotted strings.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Create a type `Path` that represents validates a possible path of a tree under the form of an array.

Related challenges:
- [Object key path](https://github.com/type-challenges/type-challenges/blob/main/questions/07258-hard-object-key-paths/README.md)

## Tips

- Distinguish leaf values from recursive objects, tuples and arrays. Decide what happens when the requested path is absent.

## Examples

```ts
declare const example: {
    foo: {
        bar: {
            a: string;
        };
        baz: {
            b: number
            c: number
        }
    };
}

// Possible solutions: 
// []
// ['foo']
// ['foo', 'bar']
// ['foo', 'bar', 'a']
// ['foo', 'baz']
// ['foo', 'baz', 'b']
// ['foo', 'baz', 'c']
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/15260-hard-tree-path-array/README.md)
- [Editable source](../../../sources/type-challenges/questions/15260-hard-tree-path-array/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/15260-hard-tree-path-array/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
