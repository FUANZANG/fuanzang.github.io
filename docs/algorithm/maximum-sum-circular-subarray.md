# 环形子数组的最大和（Maximum Sum Circular Subarray）

**难度：** Medium

## 题目描述

给定一个长度为 `n` 的环形整数数组 `nums`，返回 `nums` 的**非空子数组**的最大可能和。

**环形数组**意味着数组的末端将会与开头相连呈环状。形式上，`nums[i]` 的下一个元素是 `nums[(i + 1) % n]`，`nums[i]` 的前一个元素是 `nums[(i - 1 + n) % n]`。

子数组最多只能包含固定缓冲区 `nums` 中的每个元素一次。形式上，对于子数组 `nums[i], nums[i + 1], ..., nums[j]`，不存在 `i <= k1`、`k2 <= j` 其中 `k1 % n == k2 % n`。

### 约束条件

- `n == nums.length`
- `1 <= n <= 3 * 10^4`
- `-3 * 10^4 <= nums[i] <= 3 * 10^4`

## 示例

**输入：**
```javascript
nums = [1, -2, 3, -2]
```

**输出：**
```javascript
3
```

**解释：**
从子数组 `[3]` 得到最大和 `3`。

**输入：**
```javascript
nums = [5, -3, 5]
```

**输出：**
```javascript
10
```

**解释：**
环形子数组 `[5, 5]`（末尾的 `5` 绕回接到开头的 `5`，跨过中间的 `-3`）的和最大，为 `5 + 5 = 10`。

**输入：**
```javascript
nums = [-3, -2, -3]
```

**输出：**
```javascript
-2
```

**解释：**
所有元素都为负数时，只能选最大的那个元素（即 `-2`）。

## 提示 / 解题思路

这道题是 [最大子数组和（Maximum Subarray）](./maximum-subarray.md)（LeetCode 53）的**环形版**。核心在于：最大和子数组只有两种形态——

1. **不绕环**：最大子数组完全落在原数组内部，就是经典的 Kadane 最大子数组和，记作 `maxSum`。
2. **绕环**：最大子数组从末尾绕回开头（跨过了 `0` 号元素）。此时"被排除在外"的那一段恰好是**中间连续的一段最小子数组**。因此绕环的最大和 = 数组总和 `total` 减去最小子数组和 `minSum`。

**关键观察：** 绕环情形与不绕环情形取较大值即可覆盖所有情况。

**需要一趟扫描同时维护两个 Kadane：**
- `curMax` / `maxSum`：以当前元素结尾的最大子数组和 / 全局最大子数组和（不绕环）
- `curMin` / `minSum`：以当前元素结尾的最小子数组和 / 全局最小子数组和（用于绕环）
- `total`：数组总和

**唯一要特判的 corner case：** 当**所有元素都是负数**时，`minSum === total`（整个数组就是最小子数组），此时 `total - minSum = 0` 对应"空子数组"，是非法的。应直接返回 `maxSum`（最大的那个元素）。判别方法：`maxSum < 0` 说明全为负，返回 `maxSum`。

**伪代码思路：**
```
total, curMax, curMin = 0, nums[0], nums[0]
maxSum, minSum = nums[0], nums[0]
for num in nums:
    total += num
    curMax = max(num, curMax + num);  maxSum = max(maxSum, curMax)
    curMin = min(num, curMin + num);  minSum = min(minSum, curMin)
return maxSum < 0 ? maxSum : max(maxSum, total - minSum)
```

## 解法

一趟扫描同时跑「最大 Kadane」和「最小 Kadane」：不绕环的答案是 `maxSum`，绕环的答案是 `total - minSum`，两者取大；全负（`maxSum < 0`）时特判直接返回 `maxSum`，避免 `total - minSum` 落到空子数组。

```javascript
/**
 * @param {number[]} nums
 * @return {number}
 */
const maxSubarraySumCircular = (nums) => {
  let total = 0
  let curMax = 0
  let curMin = 0
  let maxSum = nums[0]
  let minSum = nums[0]
  for (const num of nums) {
    total += num
    curMax = Math.max(num, curMax + num)
    maxSum = Math.max(maxSum, curMax)
    curMin = Math.min(num, curMin + num)
    minSum = Math.min(minSum, curMin)
  }
  // 全为负数：total - minSum 会退化成空子数组（0），此时取最大的单个元素
  if (maxSum < 0) return maxSum
  return Math.max(maxSum, total - minSum)
}

// 验证
console.log(maxSubarraySumCircular([1, -2, 3, -2])) // 3
console.log(maxSubarraySumCircular([5, -3, 5])) // 10
console.log(maxSubarraySumCircular([-3, -2, -3])) // -2
```

- **时间复杂度：** O(n)，单次遍历。
- **空间复杂度：** O(1)，只用常数个变量。

## 补充

### 与「最大子数组和」的关系

本题正是 [最大子数组和（Maximum Subarray）](./maximum-subarray.md) 进阶挑战里提到的「数组是环形的（首尾相连），如何求解？」——多跑一遍最小 Kadane、用总和减去最小子数组和来刻画「绕环」情形即可，时间仍是 O(n)。

### 全零 / 含零的边界

若数组含 `0` 且其余非正，`maxSum = 0`，`total - minSum` 同样为 `0`，取大后返回 `0`，与非空子数组 `[0]` 的结论一致，无需额外特判；只有「全严格为负」才需要靠 `maxSum < 0` 兜底。
