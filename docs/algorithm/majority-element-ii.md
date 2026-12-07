# 多数元素 II（Majority Element II）

**难度：** Medium

## 题目描述

给定一个大小为 `n` 的整数数组，找出所有出现次数超过 `⌊n / 3⌋` 次的元素。

### 约束条件

- `1 <= nums.length <= 5 * 10^4`
- `-10^9 <= nums[i] <= 10^9`

## 示例

```
输入: nums = [3, 2, 3]
输出: [3]
解释: 3 出现 2 次，2 次 > ⌊3 / 3⌋ = 1，故 3 是答案。

输入: nums = [1]
输出: [1]

输入: nums = [1, 2]
输出: [1, 2]
解释: 1、2 各出现 1 次，1 次 > ⌊2 / 3⌋ = 0，两者都是答案。
```

## 提示 / 解题思路

- **关键观察**：出现次数超过 `⌊n / 3⌋` 的元素最多只有 **2 个**（因为若有 3 个候选，每个都超过 `n/3`，三者之和将超过 `n`，矛盾）。因此可以像「多数元素」的摩尔投票一样，**同时维护 2 个候选人 `c1`、`c2` 及其计数 `v1`、`v2`**，一遍扫描把不相关的元素抵消掉。
- **第一步（投票）**：遍历数组，遇到等于 `c1` 就 `v1++`，等于 `c2` 就 `v2++`；否则若某个计数为 0 就把它设为当前元素，否则两个计数都减一。
- **第二步（验证）**：投票结束后 `c1`、`c2` 只是「候选」，必须**重新数一遍**在数组中的真实出现次数，只有真正大于 `⌊n / 3⌋` 的才放入结果。
- 注意去重：若 `c1 === c2`，只统计一次，避免答案里出现重复。

## 解法

摩尔投票（两个候选人）：一遍扫描找出所有可能的候选元素，再回数组统计真实出现次数，筛掉不足 `⌊n / 3⌋` 的。

```javascript
/**
 * @param {number[]} nums
 * @return {number[]}
 */
const majorityElement = (nums) => {
  const n = nums.length;
  let c1 = null, c2 = null;
  let v1 = 0, v2 = 0;

  // 第一步：投票，找出最多 2 个候选
  for (const num of nums) {
    if (c1 === num) { v1++; continue; }
    if (c2 === num) { v2++; continue; }
    if (v1 === 0) { c1 = num; v1 = 1; continue; }
    if (v2 === 0) { c2 = num; v2 = 1; continue; }
    v1--;
    v2--;
  }

  // 第二步：回数组验证真实出现次数
  const countOf = (target) => {
    let count = 0;
    for (const num of nums) if (num === target) count++;
    return count;
  };

  const threshold = Math.floor(n / 3);
  const result = [];

  if (c1 !== null && countOf(c1) > threshold) result.push(c1);
  if (c2 !== null && c2 !== c1 && countOf(c2) > threshold) result.push(c2);

  return result;
}

// 验证
console.log(majorityElement([3, 2, 3])); // [3]
console.log(majorityElement([1])); // [1]
console.log(majorityElement([1, 2])); // [1, 2]
```

- **时间复杂度：** O(n)（投票、验证各一遍，常数倍）
- **空间复杂度：** O(1)（只维护两个候选与计数）

## 补充

- 本题是「多数元素」（出现超过 `⌊n / 2⌋`，候选 1 个）的推广：阈值放宽到 `⌊n / 3⌋` 时，候选最多为 2 个。
- 变形题「Boyer-Moore Majority Vote」思路可推广到超过 `⌊n / k⌋` 的 `k-1` 个候选场景。
