# 路径总和 III（Path Sum III）

**难度：** Medium

## 题目描述

给定一个二叉树的根节点 `root`，和一个整数 `targetSum`，求该二叉树里节点值之和等于 `targetSum` 的 路径 的数目。

路径 不需要从根节点开始，也不需要在叶子节点结束，但是路径方向必须是向下的（只能从父节点到子节点）。

### 约束条件

- 二叉树的节点个数的范围是 `[0, 1000]`。
- `-10^9 <= Node.val <= 10^9`。
- `-1000 <= targetSum <= 1000`。

## 示例

**示例 1：**

```
输入：root = [10,5,-3,3,2,null,11,3,-2,null,1], targetSum = 8
输出：3
解释：和等于 8 的路径有 3 条。
```

**示例 2：**

```
输入：root = [5,4,8,11,null,13,4,7,2,null,null,5,1], targetSum = 22
输出：3
```

## 提示 / 解题思路

- 暴力思路：以每个节点作为路径起点，向下 DFS 枚举所有可能终点，时间复杂度 O(n²)（或 O(n·h)）。
- 优化：前缀和 + 哈希表（类比数组题「和为 K 的子数组」的数组版思路）：
  1. 沿 DFS 从根到当前节点维护前缀和 `prefix`，用哈希表记录「根到当前节点」这条祖先链上所有历史前缀和的出现次数，初始 `sumMap[0] = 1`；
  2. 到达节点时，若 `prefix - targetSum` 在表中出现 `cnt` 次，说明有 `cnt` 条以「某个祖先之前」为起点的向下路径，其和恰好为 `targetSum`，累加 `cnt`；
  3. 递归左右子树；回溯时把当前前缀和的出现次数减 1，保证哈希表只统计祖先链、不跨子树。

## 解法

DFS 遍历过程中用哈希表记录根到当前节点路径上的前缀和出现次数；到达每个节点时，查 `prefix - targetSum` 的出现次数即为以该节点为终点的路径数，回溯时撤销计数。

```javascript
/**
 * Definition for a binary tree node.
 */
function TreeNode(val, left, right) {
  this.val = (val === undefined ? 0 : val)
  this.left = (left === undefined ? null : left)
  this.right = (right === undefined ? null : right)
}

// 按层序数组（null 占位）构造二叉树，仅用于本地验证
function buildTree(arr) {
  if (arr.length === 0 || arr[0] === null) return null
  const root = new TreeNode(arr[0])
  const queue = [root]
  let i = 1
  while (i < arr.length && queue.length > 0) {
    const node = queue.shift()
    if (i < arr.length) {
      const lv = arr[i]
      node.left = lv === null ? null : new TreeNode(lv)
      if (node.left) queue.push(node.left)
      i++
    }
    if (i < arr.length) {
      const rv = arr[i]
      node.right = rv === null ? null : new TreeNode(rv)
      if (node.right) queue.push(node.right)
      i++
    }
  }
  return root
}

/**
 * @param {TreeNode} root
 * @param {number} targetSum
 * @return {number}
 */
const pathSum = (root, targetSum) => {
  let count = 0
  const sumMap = new Map()
  sumMap.set(0, 1)
  const dfs = (node, prefix) => {
    if (!node) return
    prefix += node.val
    count += sumMap.get(prefix - targetSum) || 0
    sumMap.set(prefix, (sumMap.get(prefix) || 0) + 1)
    dfs(node.left, prefix)
    dfs(node.right, prefix)
    sumMap.set(prefix, sumMap.get(prefix) - 1)
  }
  dfs(root, 0)
  return count
}

// 验证
const tree1 = buildTree([10, 5, -3, 3, 2, null, 11, 3, -2, null, 1])
console.log(pathSum(tree1, 8)) // 3
const tree2 = buildTree([5, 4, 8, 11, null, 13, 4, 7, 2, null, null, 5, 1])
console.log(pathSum(tree2, 22)) // 3
```

- **时间复杂度：** O(n)，每个节点访问一次，哈希表操作均摊 O(1)
- **空间复杂度：** O(n)，哈希表最多存 n 个前缀和；递归栈深度 O(h)

## 补充

- 回溯时为什么必须把 `sumMap` 中当前前缀和减 1？哈希表只能统计「根到当前节点」这条祖先链上的前缀和；若不减，兄弟子树在回溯后仍会看到对方子树的路径前缀，导致错误计数。
- 相关题目：[和为 K 的子数组（Subarray Sum Equals K）](./subarray-sum-equals-k.md) 的数组版前缀和 + 哈希表思路；[二叉树中的最大路径和（Binary Tree Maximum Path Sum）](./binary-tree-maximum-path-sum.md) 的树形 DP。
