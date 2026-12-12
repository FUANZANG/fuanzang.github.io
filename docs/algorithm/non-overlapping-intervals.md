# 无重叠区间（Non-overlapping Intervals）

**难度：** Medium

## 题目描述

给定一个区间数组 `intervals`，其中 `intervals[i] = [start_i, end_i]`。你的任务是计算使剩余区间**互不重叠**所需移除的**最少**区间数量。

两个区间 `[a, b]` 与 `[c, d]` 被视为**不重叠**，当且仅当 `b <= c` 或 `d <= a`（端点相接不算重叠）。

**约束条件**：
- `1 <= intervals.length <= 50,000`
- `1 <= intervals[i][0] < intervals[i][1] <= 50,000`

## 示例

**输入**：
```javascript
intervals = [
  [1, 2],
  [2, 3],
  [3, 4],
  [1, 3],
]
```

**输出**：
```javascript
1
```

**解释**：移除 `[1, 3]` 后，剩余区间 `[1, 2]`、`[2, 3]`、`[3, 4]` 互不重叠。

**输入**：
```javascript
intervals = [
  [1, 2],
  [1, 2],
  [1, 2],
]
```

**输出**：
```javascript
2
```

**解释**：必须移除 2 个区间，才能剩下 1 个不重叠的区间。

**输入**：
```javascript
intervals = [
  [1, 2],
  [2, 3],
]
```

**输出**：
```javascript
0
```

**解释**：两个区间仅在端点处相接（`2 <= 2`），不算重叠，无需移除任何区间。

## 提示 / 解题思路

1. **换个视角**：「最少移除数 = 区间总数 − 最多能保留的互不重叠区间数」。先解决后者（最大不重叠子集），答案就出来了。

2. **排序是关键**：把区间按**右端点升序**排列。为什么按右端点而不是左端点？右端点越小，留给后面区间的空间越大，贪心选择才最优（可以用交换论证：任何最优解中第一个选中的区间都可以换成右端点最小的那个而不使解变差）。

3. **贪心遍历**：维护一个变量 `prevEnd` 记录已保留区间的右端点。依次看每个区间：
   - 若它的 `start >= prevEnd`，与已保留的区间不重叠 → 保留它，更新 `prevEnd`；
   - 若 `start < prevEnd`，重叠 → 这个区间必须被移除（当前区间右端点更大，保留它只会更亏），移除计数 +1。

4. **边界情况**：`prevEnd` 的初值取第一个区间的右端点（或直接置为负无穷，从索引 0 开始统一遍历）。

## 解法

按右端点升序排序后贪心：能保留就保留并更新右端点，重叠就计入移除数；总移除数即答案。

```javascript
/**
 * @param {number[][]} intervals
 * @return {number}
 */
const eraseOverlapIntervals = (intervals) => {
  intervals.sort((a, b) => a[1] - b[1])
  let removed = 0
  let prevEnd = intervals[0][1]
  for (let i = 1; i < intervals.length; i++) {
    if (intervals[i][0] < prevEnd) {
      removed++
    } else {
      prevEnd = intervals[i][1]
    }
  }
  return removed
}

// 验证
console.log(
  eraseOverlapIntervals([
    [1, 2],
    [2, 3],
    [3, 4],
    [1, 3],
  ]),
) // 1
console.log(
  eraseOverlapIntervals([
    [1, 2],
    [1, 2],
    [1, 2],
  ]),
) // 2
console.log(eraseOverlapIntervals([[1, 2], [2, 3]])) // 0
```

- **时间复杂度：** O(n log n)，排序占主导，贪心遍历 O(n)。
- **空间复杂度：** O(log n)，排序递归栈空间（不计输出）。

## 补充

- **进阶挑战**：本题的「最多保留互不重叠区间数」就是经典问题「课程表 II / 最大会议容量」的同型结构——贪心按结束时间排序即可。如果题目改为「每个区间有容量限制（一个时间段最多开 k 个会）」，则需要用优先队列按结束时间堆选，即 1167 题《会议室 II》。
- **相关题目**：
  - [合并重叠区间](./merge-intervals.md)：同样的排序 + 线性扫描框架，只是合并而非计数。
  - [插入区间](./insert-interval.md)：在有序不重叠区间数组上插入新区间。
  - 变形题「1167. 会议室 II」（Hard）：优先队列解法。
