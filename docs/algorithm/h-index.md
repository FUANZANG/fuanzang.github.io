# H 指数（H Index）

**难度：** Medium

## 题目描述

给定一个整数数组 `citations`，其中 `citations[i]` 表示第 `i` 篇论文被引次数。

h 指数的定义是：h 代表「高引用次数」（highly cited），一个科研人员的 h 指数是指他（她）至少发表了 `h` 篇论文，并且每篇论文被引用**至少 `h` 次**。如果无法确切计算他的 h 指数，也可以算一个被他引用次数**不超过 h 次**的 `h`。

给定引用次数数组，计算这个研究者的 h 指数。

### 约束条件

- `0 <= citations.length <= 10000`
- `0 <= citations[i] <= 100`

## 示例

```
输入：citations = [3, 0, 6, 1, 5]
输出：3
解释：这位研究者有 5 篇论文，其中 3 篇各被引用至少 3 次，
     其余每篇被引用不多于 3 次，因此 h 指数为 3。

输入：citations = [1, 3, 1]
输出：1
解释：至少 1 篇论文被引用至少 1 次，且最多 1 篇被引用超过 1 次，
     因此 h 指数为 1。
```

## 提示 / 解题思路

- 关键观察：h 指数满足「至少 h 篇论文的引用次数 ≥ h」。
- 排序法：把 `citations` 降序排列后，位置 `i`（0 基）的论文至少有 `n - i` 篇论文的引用次数 ≥ 它（因为后面比它小）。于是找最大的 `i + 1`，使得 `citations[i] >= i + 1`。
- 桶计数法（O(n)）：数组长度 n 固定，引用次数超过 n 的都可以视为 n（因为最多只有 n 篇论文），用 `count` 桶统计各引用次数出现次数，从 n 向下累加，第一次出现「累计 ≥ i」时的 i 即答案。

## 解法

降序排序后从左往右扫描，取最后一个满足 `citations[i] >= i + 1` 的位置，答案即 `i + 1`。

```javascript
/**
 * @param {number[]} citations 第 i 篇论文的引用次数
 * @return {number} h 指数
 */
const hIndex = (citations) => {
  const n = citations.length;
  citations.sort((a, b) => b - a);
  let h = 0;
  for (let i = 0; i < n; i++) {
    if (citations[i] >= i + 1) h = i + 1;
    else break; // 降序排列，后面只会更小，提前退出
  }
  return h;
}

// 验证
console.log(hIndex([3, 0, 6, 1, 5])) // 期望输出 3
console.log(hIndex([1, 3, 1]))        // 期望输出 1
console.log(hIndex([]))               // 期望输出 0（边界：无论文）
```

- **时间复杂度：** O(n log n)（排序主导）
- **空间复杂度：** O(1)（原地排序）

## 补充

- 进阶挑战：把时间复杂度降到 O(n)，用桶计数法——长度 n 的桶，引用次数按 `min(c, n)` 入桶，从 n 向下累加，第一次满足「累计 ≥ i」即返回 i。空间 O(n)。
- 相关题目：变形题「275. H 指数 II（H-Index II）」中数组已升序排序，可用二分把查找时间降到 O(log n)。
