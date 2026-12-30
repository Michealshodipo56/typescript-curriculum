# Directional Step

## Description

Declare Direction as up, down, left, right; implement move(dir: Direction): {x:number;y:number} using a switch. Up=(0,1), down=(0,-1), left=(-1,0), right=(1,0); cover all cases.

## Requirements

- Declare Direction as up, down, left, right; implement move(dir: Direction): {x:number;y:number} using a switch. Up=(0,1), down=(0,-1), left=(-1,0), right=(1,0); cover all cases.
- Implement only the named task contract in `solution.ts` (or the exact task location in the preserved training file). Keep referenced types from earlier tasks available.
- Do not use `any`, unsafe type assertions, or non-null assertions to evade the required type checks.
- Do not modify the source's assertions.

## Tips

- A switch over a finite literal union can cover every possible value.

## Examples

```text
move("up") → {x:0,y:1}; move("left") → {x:-1,y:0}.
```

## Source and scope

Adapted from TypeScript Training by Michael Birsak (MIT).

- [Original instructions](../../../sources/typescript-training/exercises/stage1/03_unions_narrowing.ts#L48)
- [Editable source](../../../sources/typescript-training/exercises/stage1/03_unions_narrowing.ts)
- [Existing check contract](../../../sources/typescript-training/exercises/stage1/03_unions_narrowing.ts)
- [MIT license and copyright](../../../sources/typescript-training/LICENSE)
