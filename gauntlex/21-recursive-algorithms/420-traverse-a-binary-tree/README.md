# Traverse a Binary Tree

## Description

Return a binary tree's inorder traversal tuple, including a null tree.

## Requirements

- Return a binary tree's inorder traversal tuple, including a null tree.
- Replace the incomplete declaration(s) in the linked `template.ts`, retaining names, parameters and any provided constraints.
- Satisfy the linked compile-time assertions (including expected-error cases). Do not use a broad `any` result or modify the assertions to force a pass.
- Folder label and metadata difficulty differ; placement follows the traversal requirements.

### Contract details from the licensed source

Implement the type version of binary tree inorder traversal.

## Tips

- Identify the recursive base case and shape of intermediate results. Work through a tiny tree, board or move sequence by hand.

## Examples

```typescript
const tree1 = {
  val: 1,
  left: null,
  right: {
    val: 2,
    left: {
      val: 3,
      left: null,
      right: null,
    },
    right: null,
  },
} as const

type A = InorderTraversal<typeof tree1> // [1, 3, 2]
```

## Source and scope

Adapted from Type Challenges by Anthony Fu and contributors (MIT). Original challenge-specific terms and examples retained where needed.

- [Original instructions](../../../sources/type-challenges/questions/03376-medium-inordertraversal/README.md)
- [Editable source](../../../sources/type-challenges/questions/03376-medium-inordertraversal/template.ts)
- [Existing check contract](../../../sources/type-challenges/questions/03376-medium-inordertraversal/test-cases.ts)
- [MIT license and copyright](../../../sources/type-challenges/LICENSE)
