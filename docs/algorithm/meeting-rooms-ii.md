# 会议室 II（Meeting Rooms II）

**难度：** Medium

## 题目描述

给定一个会议时间数组 `intervals`，其中 `intervals[i] = [start_i, end_i]` 表示第 i 场会议的开始时间与结束时间。请返回安排完所有会议所需的**最少**会议室数量。

在 `t` 时刻结束的会议与在 `t` 时刻开始的会议**不冲突**（端点相接不算重叠），可以共用同一间会议室。

**约束条件**：
- `1 <= intervals.length <= 10^4`
- `0 <= start_i < end_i <= 10^6`

## 示例

**输入**：
```javascript
intervals = [
  [0, 30],
  [5, 10],
  [15, 20],
]
```

**输出**：
```javascript
2
```

**解释**：`[0, 30]` 与 `[5, 10]`、`[15, 20]` 都重叠；但 `[5, 10]` 与 `[15, 20]` 互不重叠、可共用一间，因此至少需要 2 间会议室。

**输入**：
```javascript
intervals = [
  [7, 10],
  [2, 4],
]
```

**输出**：
```javascript
1
```

**解释**：两场会议时间不重叠（`4 <= 7`），1 间会议室即可依次容纳。

## 提示 / 解题思路

1. **转化目标**：「最少会议室数」= 任意时刻**并行会议数的最大值**（峰值）。峰值只会出现在某场会议开始或结束的时刻。
2. **扫描线**：把开始时间与结束时间分别拆成两个有序数组，双指针同时推进：
   - 若当前开始时间 `starts[s] >= ends[e]`：最早结束的那场会已结束、房间空闲，占用数 −1，`e += 1`；
   - 然后当前会议开始占用一间，占用数 +1，并刷新历史峰值。
3. **为什么成立**：每个时刻的占用数只取决于「已开始数 − 已结束数」，与会议排列顺序无关，因此扫描线统计出的峰值就是所需最少会议室数。
4. 也可用**小顶堆**维护「占用中会议室的结束时间」：按开始时间排序遍历，堆顶 ≤ 当前开始时间则弹出复用，最后堆的大小即答案。

## 解法

拆分开始/结束时间数组，双指针扫描线统计并行会议数的峰值。

```javascript
/**
 * @param {number[][]} intervals
 * @return {number}
 */
const minMeetingRooms = (intervals) => {
  const starts = intervals.map(([start]) => start).sort((a, b) => a - b)
  const ends = intervals.map(([, end]) => end).sort((a, b) => a - b)
  let s = 0
  let e = 0
  let inUse = 0
  let peak = 0
  while (s < starts.length) {
    if (starts[s] >= ends[e]) {
      inUse -= 1
      e += 1
    }
    inUse += 1
    s += 1
    peak = Math.max(peak, inUse)
  }
  return peak
}

// 验证
console.log(
  minMeetingRooms([
    [0, 30],
    [5, 10],
    [15, 20],
  ]),
) // 2
console.log(minMeetingRooms([[7, 10], [2, 4]])) // 1
```

- **时间复杂度：** O(n log n)，两次排序占主导，扫描 O(n)。
- **空间复杂度：** O(n)，两个时间数组。

## 补充

- **进阶解法（小顶堆）**：按开始时间排序，堆中存占用中会议室的结束时间；当前会议开始时间 ≥ 堆顶则弹出（复用房间），再压入本场结束时间。堆大小即答案（时间 O(n log n)，空间 O(n)）：

```javascript
class MinHeap {
  constructor() {
    this.data = []
  }

  push(v) {
    this.data.push(v)
    let i = this.data.length - 1
    while (i > 0) {
      const p = (i - 1) >> 1
      if (this.data[p] <= this.data[i]) break
      ;[this.data[p], this.data[i]] = [this.data[i], this.data[p]]
      i = p
    }
  }

  pop() {
    const top = this.data[0]
    const last = this.data.pop()
    if (this.data.length) {
      this.data[0] = last
      let i = 0
      const n = this.data.length
      for (;;) {
        const l = 2 * i + 1
        const r = 2 * i + 2
        let m = i
        if (l < n && this.data[l] < this.data[m]) m = l
        if (r < n && this.data[r] < this.data[m]) m = r
        if (m === i) break
        ;[this.data[i], this.data[m]] = [this.data[m], this.data[i]]
        i = m
      }
    }
    return top
  }

  peek() {
    return this.data[0]
  }

  get size() {
    return this.data.length
  }
}

/**
 * @param {number[][]} intervals
 * @return {number}
 */
const minMeetingRoomsHeap = (intervals) => {
  const sorted = [...intervals].sort((a, b) => a[0] - b[0])
  const heap = new MinHeap()
  for (const [start, end] of sorted) {
    if (heap.size > 0 && heap.peek() <= start) heap.pop()
    heap.push(end)
  }
  return heap.size
}

// 验证
console.log(minMeetingRoomsHeap([[0, 30], [5, 10], [15, 20]])) // 2
console.log(minMeetingRoomsHeap([[7, 10], [2, 4]])) // 1
```

- **相关题目**：
  - [合并重叠区间](./merge-intervals.md)：区间排序 + 线性扫描的同型框架。
  - [无重叠区间](./non-overlapping-intervals.md)：同属区间贪心家族，但目标是最少移除数（按结束时间贪心），与本题最小并行数（扫描线/堆）准则不同。
  - [用最少数量的箭引爆气球](./minimum-number-of-arrows-to-burst-balloons.md)：按右端点贪心的区间覆盖问题。
