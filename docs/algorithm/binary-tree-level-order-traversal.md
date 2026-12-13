# 二叉树的层序遍历（Binary Tree Level Order Traversal）

**难度：** Medium

## 题目描述

给你一个二叉树的根节点 `root` ，返回其节点值的 **层序遍历**（即按从左到右、自上而下的顺序逐层遍历，每一层的节点值收集为一个子数组）。

### 约束条件

- 树中节点数目在范围 `[0, 2000]` 内
- `-1000 <= Node.val <= 1000`

## 示例

```
输入：root = [3,9,20,null,null,15,7]
输出：[[3],[9,20],[15,7]]
```

解释：

```
        3
       / \
      9   20
         /  \
        15   7
```

逐层遍历：第一层 `[3]`，第二层 `[9,20]`，第三层 `[15,7]`。

```
输入：root = [1]
输出：[[1]]
```

```
输入：root = []
输出：[]
```

## 提示 / 解题思路

- 层序遍历是典型的 **广度优先搜索（BFS）** 场景：用一个队列逐层展开，每次取出当前层的所有节点，再把它们的子节点入队。
- 关键：每一轮循环先记录队列长度 `levelSize`（即当前层的节点个数），内层循环恰好处理这么多节点，就能把每一层的结果单独收集成一个子数组。
- 边界：根节点为空时直接返回 `[]`，避免对空树做无谓处理。

## 解法

用队列做 BFS：每层先取出整层节点收集值，再将其左右子节点入队；用「先记录层内节点数」的方式把结果按层切分。

```javascript
function TreeNode(val, left, right) {
  this.val = val === undefined ? 0 : val;
  this.left = left === undefined ? null : left;
  this.right = right === undefined ? null : right;
}

/**
 * @param {TreeNode} root
 * @return {number[][]}
 */
const levelOrder = (root) => {
  const result = [];
  if (!root) return result;
  const queue = [root];
  while (queue.length > 0) {
    const levelSize = queue.length; // 当前层的节点数
    const level = [];
    for (let i = 0; i < levelSize; i++) {
      const node = queue.shift();
      level.push(node.val);
      if (node.left) queue.push(node.left);
      if (node.right) queue.push(node.right);
    }
    result.push(level);
  }
  return result;
}

// 把 LeetCode 数组表示 [3,9,20,null,null,15,7] 构造成二叉树
const build = (arr) => {
  if (!arr || arr.length === 0) return null;
  const root = new TreeNode(arr[0]);
  const queue = [root];
  let i = 1;
  while (queue.length > 0 && i < arr.length) {
    const node = queue.shift();
    if (arr[i] !== null) node.left = new TreeNode(arr[i]);
    i++;
    if (i < arr.length && arr[i] !== null) node.right = new TreeNode(arr[i]);
    i++;
    if (node.left) queue.push(node.left);
    if (node.right) queue.push(node.right);
  }
  return root;
}

// 验证
console.log(JSON.stringify(levelOrder(build([3, 9, 20, null, null, 15, 7])))) // [[3],[9,20],[15,7]]
console.log(JSON.stringify(levelOrder(build([1])))) // [[1]]
console.log(JSON.stringify(levelOrder(build([])))) // []
```

- **时间复杂度：** O(n)，n 为节点总数，每个节点入队、出队各一次。
- **空间复杂度：** O(n)，队列最坏存储一整层节点（宽度最大为 ⌊n/2⌋）。

## 补充

- **变式题**：[二叉树的层序遍历 II](./binary-tree-level-order-traversal-ii.md)（LC 107），思路相同，只是把结果自底向上输出（先按层收集，最后整体反转）。
- **相关题目**（未收录，纯文字）：LC 104 Maximum Depth of Binary Tree（求树高，DFS 递归或 BFS 都可）；LC 637 Average of Levels in Binary Tree（在本题基础上对每层求平均）。
