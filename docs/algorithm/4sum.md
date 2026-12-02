# 四数之和（4Sum）

**难度：** Medium

## 题目描述

给你一个由 `n` 个整数组成的数组 `nums` 和一个目标值 `target`，请你找出所有满足以下条件的**不重复**四元组 `[nums[a], nums[b], nums[c], nums[d]]`：

- `0 <= a, b, c, d < n`
- `a`、`b`、`c` 和 `d` 互不相同
- `nums[a] + nums[b] + nums[c] + nums[d] == target`

你可以按任意顺序返回答案。

### 约束条件

- `1 <= nums.length <= 200`
- `-10^9 <= nums[i] <= 10^9`
- `-10^9 <= target <= 10^9`

## 示例

**示例 1：**

```
输入：nums = [1, 0, -1, 0, -2, 2], target = 0
输出：[[-2, -1, 1, 2], [-2, 0, 0, 2], [-1, 0, 0, 1]]
解释：
-2 + (-1) + 1 + 2 = 0
-2 + 0 + 0 + 2 = 0
-1 + 0 + 0 + 1 = 0
```

**示例 2：**

```
输入：nums = [2, 2, 2, 2, 2], target = 8
输出：[[2, 2, 2, 2]]
解释：
2 + 2 + 2 + 2 = 8
```

## 提示 / 解题思路

在查看答案之前，建议先自己思考！以下是几个引导性问题：

1. **暴力解法**：用四层循环枚举所有四元组，时间复杂度是 O(n⁴)。能否优化？

2. **从 3Sum 到 4Sum**：本题是「三数之和」的推广。固定前两个数 `nums[i]`、`nums[j]` 后，问题就转化为：在剩余区间里找两个数，使它们的和等于 `target - nums[i] - nums[j]`——这正是「有序数组两数之和」，可以用双指针一次扫完。

3. **排序 + 固定两层 + 双指针**：
   - 先对 `nums` 排序；
   - 外层双循环固定 `i`、`j`；
   - 内层用左右双指针 `lo`、`hi` 在 `[j+1, n-1]` 区间内找两数之和。
   - 注意三层循环的边界：`i < n - 3`、`j < n - 2`，保证右侧至少还能取到两个数。

4. **去重是关键！**（与 3Sum 同理）
   - 外层：`i > 0 && nums[i] === nums[i - 1]` 时跳过；
   - 中层：`j > i + 1 && nums[j] === nums[j - 1]` 时跳过；
   - 双指针命中一组后，`lo`、`hi` 各自跳过重复值，避免产生重复四元组。

## 解法

排序后固定前两个数 `nums[i]`、`nums[j]`，在剩余区间用双指针寻找两数之和等于 `target - nums[i] - nums[j]`；三处跳过重复值实现去重。

```javascript
/**
 * @param {number[]} nums
 * @param {number} target
 * @return {number[][]}
 */
const fourSum = (nums, target) => {
  const res = []
  nums.sort((a, b) => a - b)
  const n = nums.length
  for (let i = 0; i < n - 3; i++) {
    if (i > 0 && nums[i] === nums[i - 1]) continue
    for (let j = i + 1; j < n - 2; j++) {
      if (j > i + 1 && nums[j] === nums[j - 1]) continue
      let lo = j + 1
      let hi = n - 1
      while (lo < hi) {
        const sum = nums[i] + nums[j] + nums[lo] + nums[hi]
        if (sum === target) {
          res.push([nums[i], nums[j], nums[lo], nums[hi]])
          while (lo < hi && nums[lo] === nums[lo + 1]) lo++
          while (lo < hi && nums[hi] === nums[hi - 1]) hi--
          lo++
          hi--
        } else if (sum < target) {
          lo++
        } else {
          hi--
        }
      }
    }
  }
  return res
}

// 验证
console.log(JSON.stringify(fourSum([1, 0, -1, 0, -2, 2], 0))) // [[-2,-1,1,2],[-2,0,0,2],[-1,0,0,1]]
console.log(JSON.stringify(fourSum([2, 2, 2, 2, 2], 8))) // [[2,2,2,2]]
```

- **时间复杂度：** O(n³)
- **空间复杂度：** O(1)（忽略返回结果；排序栈空间 O(log n)）

## 补充

- 本题是「三数之和」的推广：把固定层数从 1 层增加到 2 层，整体思路完全一致。可参考 [三数之和](./3sum.md) 与 [两数之和](./two-sum.md)。
- 进阶挑战：将思路泛化为「K 数之和」——递归地把 k 层递减到 2 层再用双指针，即可统一解决 2Sum / 3Sum / 4Sum。
