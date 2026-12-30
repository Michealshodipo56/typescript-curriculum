# Extend a Date Module

## Description

Augment date-wizard's existing callable namespace to include the time fields and pad method demonstrated by the JavaScript implementation; do not replace existing declarations.

## Requirements

- Augment date-wizard's existing callable namespace to include the time fields and pad method demonstrated by the JavaScript implementation; do not replace existing declarations.
- Retain the supplied fixtures, API names and behavior. Do not make a failing type pass by replacing meaningful types with `any`.
- Work in the indicated source entry point and retain its existing assertions. Use the bundled declaration fixtures where relevant.
- Modify `module-augmentations/date-wizard/index.ts`, not the bundled JavaScript implementation.
- Edit the tracked module-augmentations/date-wizard/index.ts file; the UI maps it to a virtual .d.ts path.

## Tips

- Module augmentation extends an existing declaration without redefining the library.

## Examples

```text
Call the original date-wizard function as before; the returned fields and exported pad helper are now typed.
```

## Source and scope

Adapted from TypeScript Exercises by Dulin Marat (MIT).

- [Original instructions](../../../sources/typescript-exercises/src/exercises/13/index.ts)
- [Editable source](../../../sources/typescript-exercises/src/exercises/13/module-augmentations/date-wizard/index.ts)
- [Existing check contract](../../../sources/typescript-exercises/src/exercises/13/test.ts)
- [MIT license and copyright](../../../sources/typescript-exercises/LICENSE)
