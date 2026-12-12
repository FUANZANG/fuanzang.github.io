# 找到所有数组中消失的数字（Find All Numbers Disappeared in an Array）

**难度：** Medium

## 题目描述

给你一个数组 `nums`，该数组长度为 `n`，其中 `nums[i]` 介于 `1` 到 `n`（含 `1` 和 `n`）之间。找出在 `[1, n]` 范围内没有出现在数组中的数字。

### 约束条件

- `n == nums.length`
- `1 <= n <= 10^5`
- `1 <= nums[i] <= n`

**进阶：** 你能在 `O(n)` 时间复杂度内、不使用额外空间的条件下解决此问题吗？（返回的列表不计入额外空间。）

## 示例

```
输入：nums = [4,3,2,7,8,2,3,1]
输出：[5,6]
```

```
输入：nums = [1,1]
输出：[2]
```

## 提示 / 解题思路

- 数值范围 `[1, n]` 恰好与下标一一对应：数字 `v` 应该「标记」的位置是 `v - 1`。
- 没有额外空间时，可以利用数组自身做标记：遍历一次，把「值 v 出现过」这件事记录到下标 `v-1` 上。
- 标记方法：把 `nums[v-1]` 变为负数。注意 `v` 可能已被取过绝对值（重复访问），取 `Math.abs(v)` 再定位，且只在 `nums[idx] > 0` 时取负，避免二次取负。
- 第二遍扫描：下标 `i` 处仍为正数，说明数字 `i+1` 从未出现，即为缺失数字。
- 若允许 O(n) 空间，直接建 `Set` 再扫 `1..n` 判存在性即可。

## 解法

原地负数标记法：第一遍把「值出现过」标记到对应下标上，第二遍收集仍为正的位对应的缺失数字。

```javascript
/**
 * @param {number[]} nums
 * @return {number[]}
 */
const findDisappearedNumbers = (nums) => {
  // 第一遍：数字 v 出现过 => 把下标 v-1 处的值取负作为标记
  for (const v of nums) {
    const idx = Math.abs(v) - 1
    if (nums[idx] > 0) nums[idx] = -nums[idx]
  }
  // 第二遍：下标 i 仍为正 => 数字 i+1 缺失
  const missing = []
  for (let i = 0; i < nums.length; i++) {
    if (nums[i] > 0) missing.push(i + 1)
  }
  return missing
}

// 验证
console.log(findDisappearedNumbers([4, 3, 2, 7, 8, 2, 3, 1])) // [5, 6]
console.log(findDisappearedNumbers([1, 1])) // [2]
```

- **时间复杂度：** O(n)
- **空间复杂度：** O(1)（原地标记，不计返回数组）

## 补充

- 相关题目：[找出数组中的重复数字（Find the Duplicate Number）](./find-the-duplicate-number.md)、[缺失的第一个正数（First Missing Positive）](./first-missing-positive.md)，都是「用数组自身做标记」的变体。
