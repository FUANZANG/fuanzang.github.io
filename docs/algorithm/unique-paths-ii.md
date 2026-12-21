# 不同路径 II（Unique Paths II）

**难度：** Medium

## 题目描述

一个机器人位于一个 `m x n` 网格的左上角（标记为 "Start"）。

机器人每次只能向下或者向右移动一步。机器人试图到达网格的右下角（标记为 "Finish"）。

现在假设网格中某些格子是障碍物，返回机器人从网格的左上角到右下角在**不经过任何障碍格**的前提下，可以到达的不同路径的总数量。

`obstacleGrid` 中的 `0` 和 `1` 分别代表**障碍物**和**空地**。

### 约束条件

- `m == obstacleGrid.length`
- `n == obstacleGrid[i].length`
- `1 <= m, n <= 100`
- `obstacleGrid[i][j]` 是 `0` 或 `1`
- 题目答案保证小于等于 `2 * 10^9`

## 示例

**示例 1：**

```
输入：obstacleGrid = [[0,0,0],[0,1,0],[0,0,0]]
输出：2
解释：
3x3 网格的中间有一个障碍物。
到达右下角共有 2 条路径：
1. 向右 -> 向右 -> 向下 -> 向下
2. 向下 -> 向下 -> 向右 -> 向右
```

**示例 2：**

```
输入：obstacleGrid = [[0,1],[0,0]]
输出：1
```

## 提示 / 解题思路

这是 [不同路径](./unique-paths.md)（LeetCode 62）的直接扩展，只多了一条规则：障碍格不可经过。

- **状态定义**：`dp[i][j]` 表示从起点到达网格 `(i, j)` 的不同路径数。
- **状态转移**：只能从上方或左方走到 `(i, j)`，故 `dp[i][j] = dp[i-1][j] + dp[i][j-1]`；但若 `(i, j)` 是障碍格，则 `dp[i][j] = 0`（所有经过该格的路径全部作废）。
- **首行 / 首列**：无障碍时默认只有 1 条路径到达，但一旦首行或首列出现障碍格，其后的格子全部为 0——机器人无法「跨过」障碍。

由于每个状态只依赖上方和左方，可用一维滚动数组把空间优化到 O(n)：按行从上到下、按列从左到右遍历时，`dp[j]`（尚未更新的旧值）就是「上方」的路径数，`dp[j-1]`（已更新的新值）就是「左方」的路径数。首列 `j === 0` 只能从上方来，无障时 `dp[0]` 保持上一行的值即可，遇到障碍则置 0。

## 解法

动态规划 + 一维滚动数组：障碍格直接清零，非障碍格等于「上方 + 左方」的路径数之和。

```javascript
/**
 * @param {number[][]} obstacleGrid
 * @return {number}
 */
const uniquePathsWithObstacles = (obstacleGrid) => {
  const m = obstacleGrid.length;
  const n = obstacleGrid[0].length;
  const dp = new Array(n).fill(0);
  // 起点：不是障碍则初始化 1 条路径
  if (obstacleGrid[0][0] === 0) dp[0] = 1;

  for (let i = 0; i < m; i++) {
    for (let j = 0; j < n; j++) {
      if (i === 0 && j === 0) continue; // 已初始化
      if (obstacleGrid[i][j] === 1) {
        dp[j] = 0; // 障碍格：经过它的路径全部清零
      } else if (j > 0) {
        dp[j] += dp[j - 1]; // 上方（dp[j] 旧值）+ 左方（dp[j-1] 新值）
      }
      // j === 0：首列只能从上方来，无障时 dp[0] 保持上一行的值
    }
  }

  return dp[n - 1];
};

// 验证
console.log(uniquePathsWithObstacles([[0, 0, 0], [0, 1, 0], [0, 0, 0]])); // 2
console.log(uniquePathsWithObstacles([[0, 1], [0, 0]])); // 1
console.log(uniquePathsWithObstacles([[0]])); // 1
console.log(uniquePathsWithObstacles([[1]])); // 0
console.log(uniquePathsWithObstacles([[0, 0, 1], [0, 0, 0], [0, 0, 0]])); // 5
console.log(uniquePathsWithObstacles([[0, 1, 0], [0, 0, 0]])); // 1
```

- **时间复杂度：** O(m × n)
- **空间复杂度：** O(n)

## 补充

- 无障碍时退化为 [不同路径](./unique-paths.md)（LeetCode 62），那道题还可以用组合数学 C(m+n-2, m-1) 求解；但一旦有障碍格，组合公式不再适用，只能用动态规划。
- 答案保证 ≤ `2 * 10^9`（小于 `2^53`），JavaScript 普通 `number` 即可，无需 BigInt；若去掉该保证，路径数会呈指数增长，需用 BigInt 数组或取模运算。
