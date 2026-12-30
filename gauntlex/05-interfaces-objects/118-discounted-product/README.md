# Discounted Product

## Description

Extend Product as DiscountedProduct with discountPercent:number; declare sale with id 2, name Sapiens, price 25, discountPercent 20. Implement finalPrice(p: DiscountedProduct): number rounding the discounted price to two decimal places.

## Requirements

- Extend Product as DiscountedProduct with discountPercent:number; declare sale with id 2, name Sapiens, price 25, discountPercent 20. Implement finalPrice(p: DiscountedProduct): number rounding the discounted price to two decimal places.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- Extend the existing product fields rather than writing them again.

## Examples

```text
finalPrice({id:2,name:"Book",price:25,discountPercent:20}) → 20.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage2/05_interfaces.ts#L42)
- [Editable source](../../../sources/typescript-training/exercises/stage2/05_interfaces.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage2/05_interfaces.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
