# 整数拆分（Integer Break）

**难度：** Medium

## 题目描述

给定一个正整数 `n`，将其拆分为 `k` 个正整数的和（`k >= 2`），使得这些整数的乘积最大。

返回你可以获得的**最大乘积**。

### 约束条件

- `2 <= n <= 58`

## 示例

```
示例 1：
输入：n = 2
输出：1
解释：2 = 1 + 1, 1 × 1 = 1。

示例 2：
输入：n = 10
输出：36
解释：10 = 3 + 3 + 4, 3 × 3 × 4 = 36。
```

## 提示 / 解题思路

**核心观察（贪心）：尽可能把数拆成 3。**

- 对任意 `m >= 5`，都有 `3 * (m - 3) > m`（等价于 `2m > 9`），即从一块 `>= 5` 的数里拆出一个 `3`，乘积只会变大。因此最优拆法里每一块至多为 `3` 或 `4`（而 `4 = 2 + 2`，乘积不变）。
- 唯一要避开的坑是**余数为 1**：此时把末端的 `3 + 1` 换成 `2 + 2`（因为 `2 × 2 > 3 × 1`），乘积更大。

所以按 `n % 3` 分类：

- 余 `0`：全是 `3` → `3^(n/3)`
- 余 `1`：拿出一个 `3` 与 `1` 合成 `4` → `3^(n/3 - 1) * 4`
- 余 `2`：多出来一个 `2` → `3^(n/3) * 2`

特例：`n = 2 → 1`，`n = 3 → 2`（必须至少拆成 2 块）。

## 解法

贪心分类：尽量拆成 3，余 1 时把 `3+1` 换成 `2+2`，用 `Math.pow` 一步算出，O(1)。

```javascript
/**
 * @param {number} n 正整数
 * @return {number} 拆分后最大的乘积
 */
const integerBreak = (n) => {
  if (n === 2) return 1; // 2 = 1 + 1
  if (n === 3) return 2; // 3 = 1 + 2
  const q = n % 3;
  const a = Math.floor(n / 3);
  if (q === 0) return Math.pow(3, a);         // 全部拆成 3
  if (q === 1) return Math.pow(3, a - 1) * 4; // 余 1：把一个 3+1 换成 2+2
  return Math.pow(3, a) * 2;                  // 余 2：(a 个 3) + 2
};

// 验证
console.log(integerBreak(2));  // 1
console.log(integerBreak(10)); // 36
console.log(integerBreak(4));  // 4
console.log(integerBreak(58)); // 1549681956
```

- **时间复杂度：** O(1)
- **空间复杂度：** O(1)

## 补充

**动态规划解法（O(n)，更通用）：** 一维 DP，`dp[i]` 表示把 `i` 拆成**至少两个**正整数和的最大乘积。枚举第一份 `j`，剩下 `i - j` 要么不再拆（取 `i - j` 本身），要么继续拆（取 `dp[i - j]`），取较大者：

```javascript
/**
 * @param {number} n 正整数
 * @return {number} 拆分后最大的乘积
 */
const integerBreakDP = (n) => {
  const dp = new Array(n + 1).fill(0);
  dp[1] = 1;
  for (let i = 2; i <= n; i++) {
    for (let j = 1; j < i; j++) {
      dp[i] = Math.max(dp[i], j * Math.max(dp[i - j], i - j));
    }
  }
  return dp[n];
};

// 验证
console.log(integerBreakDP(10)); // 36
```

- **时间复杂度：** O(n²)
- **空间复杂度：** O(n)

**相关题目：** [零钱兑换（Coin Change）](./coin-change.md)（同为整数上的 1D 动态规划）；完全平方数（LeetCode 279，Perfect Squares，同类型"拆成若干个、求最优"的 DP）。
