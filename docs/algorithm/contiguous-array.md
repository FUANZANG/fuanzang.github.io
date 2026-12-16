# 连续数组（Contiguous Array）

**难度：** Medium

## 题目描述

给定一个二进制数组 `nums`，请计算**最多**有多少数是连续的 1 和 0（子数组中 0 和 1 的数量相等），并返回这个**最长连续子数组的长度**。如果不存在符合条件的子数组，返回 0。

### 约束条件

- `1 <= nums.length <= 10^4`
- `nums[i]` 是 0 或者 1

## 示例

```
示例 1：
输入：nums = [0,1]
输出：2
解释：[0, 1] 是符合条件的最长子数组。

示例 2：
输入：nums = [0,1,0]
输出：2
解释：[0, 1] 或 [1, 0] 是符合条件的最长子数组。
```

## 提示 / 解题思路

**关键变换：把「0 和 1 数量相等」转成「前缀和相等」。**

- 把 `0` 看成 `-1`、`1` 看成 `1`，则子数组中 0 和 1 数量相等 ⇔ 该子数组的（变换后）和为 0。
- 设 `prefix[i]` 为前 `i` 个元素变换后的和。若 `prefix[i] === prefix[j]`（`i < j`），说明子数组 `nums[i..j-1]` 的和为 0，即 0 和 1 数量相等，长度为 `j - i`。
- 因此只需记录每个前缀和**第一次**出现的位置，再扫一遍：同一前缀和再次出现时，用「当前位置 - 首次位置」更新答案。
- 细节：`prefix[0] = 0` 要在开头记为下标 `-1`，这样从数组开头就满足条件的子数组（如 `[0,1]`）也能被正确算出长度 2。

## 解法

0 视为 -1 求前缀和，用哈希表记录每个和的首次下标，和重复时更新最大长度，一次遍历 O(n)。

```javascript
/**
 * @param {number[]} nums 只含 0/1 的二进制数组
 * @return {number} 0 和 1 数量相等的最长连续子数组长度
 */
const findMaxLength = (nums) => {
  const firstSeen = new Map();
  firstSeen.set(0, -1); // 前缀和 0 首次出现在「虚拟」下标 -1
  let sum = 0;
  let maxLen = 0;
  for (let i = 0; i < nums.length; i++) {
    sum += nums[i] === 1 ? 1 : -1;
    if (firstSeen.has(sum)) {
      maxLen = Math.max(maxLen, i - firstSeen.get(sum));
    } else {
      firstSeen.set(sum, i); // 只记录首次出现
    }
  }
  return maxLen;
};

// 验证
console.log(findMaxLength([0, 1])); // 2
console.log(findMaxLength([0, 1, 0])); // 2
console.log(findMaxLength([0, 0, 1, 1, 0, 1, 1, 0])); // 8
```

- **时间复杂度：** O(n)
- **空间复杂度：** O(n)

## 补充

**相关题目：** [和为 K 的子数组（Subarray Sum Equals K）](./subarray-sum-equals-k.md) —— 同为「前缀和 + 哈希表」套路（本题是 K = 0 的特例，且 0 记为 -1）。变形题「最长无重复字符子串」见 [最长无重复字符子串的长度（Longest Substring Without Repeating Characters）](./longest-substring-without-repeating-characters.md)，窗口约束从「和」换成了「字符去重」，思路同源。
