# 子集 II（Subsets II）

**难度：** Medium

## 题目描述

给你一个整数数组 `nums`，其中可能包含重复元素，请你返回该数组所有可能的子集（幂集）。

解集**不能**包含重复的子集。返回的解集中，子集之间顺序不同也算不同。

### 约束条件

- `1 <= nums.length <= 10`
- `-10 <= nums[i] <= 10`

## 示例

### 示例 1

```
输入：nums = [1,2,2]
输出：[[],[1],[1,2],[1,2,2],[2],[2,2]]
```

### 示例 2

```
输入：nums = [0]
输出：[[],[0]]
```

## 提示 / 解题思路

本题是「子集（Subsets）」的去重升级版，核心是**排序 + 同层去重**的回溯：

- **先排序**：把相同数字集中到一起，重复元素才会相邻，才有机会去重。
- **回溯生成所有子集**：从 `start` 位置开始向右选元素，每个位置都有「选 / 不选」两条路，天然生成幂集。
- **同层去重是关键**：在同一层（即同一个 `start` 出发的 for 循环里），如果当前元素和上一个元素相同（`nums[i] === nums[i - 1]` 且 `i > start`），就跳过它。原因：同一层的重复值只会生成重复子集；而跨层（即 `i === start`）的重复值必须允许，它是「上一个子集继续加长」的合法路径。
- 注意去重条件是 `i > start` 而非 `i > 0`——写错就会把合法的连续取用（如 `[0,0]` 中的 `[0,0]`）漏掉。

## 解法

排序后回溯枚举所有子集，在同一层用「跳过与前一位置相同的元素」实现去重。

```javascript
/**
 * @param {number[]} nums
 * @return {number[][]}
 */
const subsetsWithDup = (nums) => {
  nums.sort((a, b) => a - b);
  const res = [];
  const path = [];
  const backtrack = (start) => {
    res.push([...path]);
    for (let i = start; i < nums.length; i++) {
      // 同层去重：同一层内跳过与前一个位置相同的元素
      if (i > start && nums[i] === nums[i - 1]) continue;
      path.push(nums[i]);
      backtrack(i + 1);
      path.pop();
    }
  };
  backtrack(0);
  return res;
}

// 验证
console.log(JSON.stringify(subsetsWithDup([1, 2, 2])))
// 期望：[[],[1],[1,2],[1,2,2],[2],[2,2]]

console.log(JSON.stringify(subsetsWithDup([0])))
// 期望：[[],[0]]
```

- **时间复杂度：** O(n · 2^n)，n 为数组长度，每个元素取或不取，去重后最坏仍为指数级。
- **空间复杂度：** O(2^n)，存放结果子集（不计返回数组则为 O(n) 递归栈深度）。

## 补充

- 进阶挑战：不排序，改用「每个不同数字最多出现几次」的频率计数 + 按频次回溯（每种数字选 0~cnt 次），时间复杂度 O(m · 2^m)（m 为去重后不同数字个数），对重复元素极多的输入更快。
- 相关题目：[子集（Subsets）](./subsets.md)、[全排列（Permutations）](./permutations.md)、[组合总和（Combination Sum）](./combination-sum.md)。
