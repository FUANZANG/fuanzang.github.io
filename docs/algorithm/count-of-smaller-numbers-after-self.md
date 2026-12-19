# 计算右侧小于当前元素的个数（Count of Smaller Numbers After Self）

**难度：** Hard

## 题目描述

给你一个整数数组 `nums`，按要求返回一个新数组 `counts`。数组 `counts` 有该性质：`counts[i]` 的值是 `nums[i]` 右侧小于 `nums[i]` 的元素的数量。

### 约束条件

- `1 <= nums.length <= 10^5`
- `-10^4 <= nums[i] <= 10^4`

## 示例

示例 1：

```
输入：nums = [5,2,6,1]
输出：[2,1,1,0]
```

解释：

- 5 的右侧有 **2** 个更小的元素（2 和 1）
- 2 的右侧仅有 **1** 个更小的元素（1）
- 6 的右侧有 **1** 个更小的元素（1）
- 1 的右侧有 **0** 个更小的元素

示例 2：

```
输入：nums = [-1]
输出：[0]
```

## 提示 / 解题思路

- 朴素做法：对每个 `i` 扫一遍 `[i+1, n)` 计数，O(n²)；n 到 10^5 时 O(n²) 约 10^10 次操作，需要做到 O(n log n)。
- 换个视角：`nums[i]` 右侧更小元素的数量，等价于「**从右往左**扫描，每一步查询已插入值中比当前值小的个数」。已插入的元素恰好就是「右侧的元素」，所以问题归结为一个数据结构，需要支持：
  1. **前缀频次查询**：已插入值中 < x 的个数；
  2. **单点插入**：插入一个值 x。
- 值域不一定小，先做**离散化（坐标压缩）**：对 nums 去重 + 排序，把每个值映射成 1 起始的 rank；「严格更小」就变成「rank 更小」。
- **树状数组（BIT / Fenwick 树）** 维护 rank 空间上的频次表：`update(x)` 在 rank x 处加 1；`query(x)` 求已插入值中 rank ≤ x 的总个数；查严格更小的个数就是 `query(rank - 1)`，等值自然被排除。
- 伪代码思路：

  ```
  从 n-1 到 0 依次处理 i：
      r = rank(nums[i])
      ans[i] = query(r - 1)   // 已插入值中严格更小的个数
      update(r)               // 把 nums[i] 插入
  ```

- 每次查询 / 更新 O(log m)（m 为去重后值个数），总计 O(n log n)。
- 另一条 O(n log n) 路线：归并统计逆序——归并时从**左半**取一个元素时，右半已放入的每个元素都严格在它右侧且更小，把已放入右半元素个数累加到该元素的答案上。

## 解法

从右往左扫描，值离散化后插入树状数组，查询 rank-1 的前缀和即得严格更小的个数。

```javascript
/**
 * @param {number[]} nums
 * @return {number[]}
 */
const countSmaller = (nums) => {
  const n = nums.length;
  // 离散化：去重 + 排序，值 -> 1 起始的 rank
  const sorted = [...new Set(nums)].sort((a, b) => a - b);
  const rank = new Map();
  sorted.forEach((v, i) => rank.set(v, i + 1));
  const m = sorted.length;

  // 树状数组（1 起始下标）
  const bit = new Array(m + 1).fill(0);
  const update = (i) => {
    for (; i <= m; i += i & -i) bit[i] += 1;
  };
  const query = (i) => {
    let s = 0;
    for (; i > 0; i -= i & -i) s += bit[i];
    return s;
  };

  const ans = new Array(n).fill(0);
  for (let i = n - 1; i >= 0; i--) {
    const r = rank.get(nums[i]);
    ans[i] = query(r - 1); // 已插入值中严格更小的个数（等值不计）
    update(r);
  }
  return ans;
};

// 验证
console.log(countSmaller([5, 2, 6, 1])); // [2, 1, 1, 0]
console.log(countSmaller([-1])); // [0]
console.log(countSmaller([-1, -1])); // [0, 0] 等值不计入
```

- **时间复杂度：** O(n log n)（n 为数组长度）
- **空间复杂度：** O(n)（树状数组 + 离散化表 + 结果数组）

## 补充

- 本题 |nums[i]| ≤ 10^4，也可以跳过离散化：直接用 `值 + 10^4 + 1` 作为 1 起始的树状数组下标，开 20001 个位置的 BIT。离散化是值域无界时的通用形态。
- 归并变体同为 O(n log n) 时间 / O(n) 空间，是「逆序对计数」的经典写法：归并时从左半取元素，右半已放入的元素都严格在右侧且更小，把它们已放入的个数累加到该元素答案上即可。
- 相关题目：变形「493. 翻转对」（统计 i<j 且 nums[i] > 2×nums[j] 的个数，同样是离线 + 树状数组 + 坐标压缩框架）。
