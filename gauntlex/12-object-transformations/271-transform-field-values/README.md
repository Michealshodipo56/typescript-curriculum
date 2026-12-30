# Transform Field Values

## Description

Map property values through one or more conversion rules while leaving unmatched types unchanged.

## Requirements

- Map property values through one or more conversion rules while leaving unmatched types unchanged.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement `MapTypes<T, R>` which will transform types in object T to different types defined by type R which has the following structure



## Examples:



Be aware that user can provide a union of types:


If the type doesn't exist in our map, leave it as it was:

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```ts
type StringToNumber = {
  mapFrom: string; // value of key which value is string
  mapTo: number; // will be transformed for number
}
```

```ts
type StringToNumber = { mapFrom: string; mapTo: number;}
MapTypes<{iWillBeANumberOneDay: string}, StringToNumber> // gives { iWillBeANumberOneDay: number; }
```

```ts
type StringToNumber = { mapFrom: string; mapTo: number;}
type StringToDate = { mapFrom: string; mapTo: Date;}
MapTypes<{iWillBeNumberOrDate: string}, StringToDate | StringToNumber> // gives { iWillBeNumberOrDate: number | Date; }
```

```ts
type StringToNumber = { mapFrom: string; mapTo: number;}
MapTypes<{iWillBeANumberOneDay: string, iWillStayTheSame: Function}, StringToNumber> // // gives { iWillBeANumberOneDay: number, iWillStayTheSame: Function }
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/05821-medium-maptypes/README.md)
- [Editable source](../../../sources/type-challenges/questions/05821-medium-maptypes/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/05821-medium-maptypes/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
