# Reverse Key-Value Mapping

## Description

Swap object keys and supported primitive values, converting values to valid property-key forms.

## Requirements

- Swap object keys and supported primitive values, converting values to valid property-key forms.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.

### Contract details from the licensed source

Implement the type of `just-flip-object`. Examples:



No need to support nested objects and values which cannot be object keys such as arrays

## Tips

- Separate selecting the keys from preserving each key’s original value and modifiers. Check missing keys and collisions against the contract.

## Examples

```typescript
Flip<{ a: "x", b: "y", c: "z" }>; // {x: 'a', y: 'b', z: 'c'}
Flip<{ a: 1, b: 2, c: 3 }>; // {1: 'a', 2: 'b', 3: 'c'}
Flip<{ a: false, b: true }>; // {false: 'a', true: 'b'}
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/04179-medium-flip/README.md)
- [Editable source](../../../sources/type-challenges/questions/04179-medium-flip/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/04179-medium-flip/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
