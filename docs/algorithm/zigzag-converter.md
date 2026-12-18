# Z 字形变换（Zigzag Conversion）

**难度：** Medium

## 题目描述

将一个给定字符串 `s` 根据给定的行数 `numRows`，以从上往下、从左到右进行 Z 字形排列。

比如输入字符串为 `"PAYPALISHIRING"`，行数为 3 时，排列如下：

```text
P   A   H   N
A P L S I I G
Y   I   R
```

之后，你的输出需要从左往右逐行读取，产生出一个新的字符串，比如 `"PAHNAPLSIIGYIR"`。

请你实现这个将字符串进行指定行数变换的函数：`string convert(string s, int numRows)`。

### 约束条件

- `1 <= s.length <= 1000`
- `s` 由英文字母（小写和大写）、`','` 和 `'.'` 组成
- `1 <= numRows <= 1000`

## 示例

**示例 1：**

```text
输入：s = "PAYPALISHIRING", numRows = 3
输出："PAHNAPLSIIGYIR"
解释：按 3 行 Z 字形排列后，第 0 行 "PAHN"、第 1 行 "APLSIIG"、第 2 行 "YIR"，
     逐行拼接即得 "PAHNAPLSIIGYIR"。
```

**示例 2：**

```text
输入：s = "PAYPALISHIRING", numRows = 4
输出："PINALSIGYAHRPI"
解释：按 4 行 Z 字形排列后，第 0 行 "PIN"、第 1 行 "ALSIG"、
     第 2 行 "YAHR"、第 3 行 "PI"，逐行拼接即得 "PINALSIGYAHRPI"。
```

**示例 3：**

```text
输入：s = "A", numRows = 1
输出："A"
解释：只有一行，无需变换，原样返回。
```

## 提示 / 解题思路

最直觉的做法是按 `numRows × 列数` 建一个二维网格把字符摆进去再按行读取——但 Z 字形里大量格子是空的，二维网格浪费空间，也不优雅。

关键观察：真正影响答案的只有两件事——**每个字符落在第几行**、**同一行内字符的先后顺序**。于是可以只用 `numRows` 个「行桶」（数组）来收集，而不需要二维网格。

1. **行的规律**：字符按「下到下、再上到下」的 Z 字形走，行下标序列为
   `0, 1, 2, …, numRows-1, numRows-2, …, 1, 0, 1, …`，
   一个周期长度为 `2 * numRows - 2`。

2. **方向翻转**：维护一个方向量 `dir`（`1` 向下、`-1` 向上）。每当到达首行（`row === 0`）或末行（`row === numRows - 1`）时，让 `dir = -dir` 翻转方向，然后 `row += dir`。

3. **拼接**：遍历完后把 `numRows` 个桶依次 `join` 起来即为答案。

4. **边界特判**：`numRows === 1` 时周期为 0、方向会原地打转，必须先直接返回原串 `s`。

## 解法

一句话思路：用 `numRows` 个桶按「当前行下标」收集字符，行下标按 `0→1→…→numRows-1→…→1→0` 周期变化、到达首/末行翻转方向，最后逐行拼接。

```javascript
/**
 * @param {string} s
 * @param {number} numRows
 * @return {string}
 */
const convert = (s, numRows) => {
  // 只有一行（或空串）时无需变换，直接返回
  if (numRows === 1) return s

  // numRows 个「行桶」，分别收集落在该行的字符
  const rows = new Array(numRows)
  for (let i = 0; i < numRows; i++) rows[i] = []

  let row = 0   // 当前字符落在第几行
  let dir = -1  // 方向：-1 表示「向上」、1 表示「向下」；首个字符 row===0 时会翻转为向下

  for (const ch of s) {
    rows[row].push(ch)
    // 到达首行或末行 → 方向翻转
    if (row === 0 || row === numRows - 1) dir = -dir
    row += dir
  }

  // 逐行拼接
  return rows.map((r) => r.join('')).join('')
}

// 验证
console.log(convert("PAYPALISHIRING", 3)) // PAHNAPLSIIGYIR
console.log(convert("PAYPALISHIRING", 4)) // PINALSIGYAHRPI
console.log(convert("A", 1))             // A
```

- **时间复杂度：** O(n)，`n = s.length`；每个字符只做 O(1) 的入桶操作，最后拼接也是 O(n)。
- **空间复杂度：** O(n)，`rows` 桶数组总共存 `n` 个字符。

## 补充

**进阶：用「周期公式」直接算行下标，免去方向变量。**
每个字符下标 `i` 对应哪一行，可由周期 `cycle = 2 * numRows - 2` 直接求出：
`pos = i % cycle`；若 `pos < numRows` 则落在第 `pos` 行，否则落在第 `2 * numRows - 2 - pos` 行。
这样一次遍历即可定位行号，不必维护 `dir`，也方便按行直接拼串；时间仍为 O(n)。

**边界提醒**：`numRows === 1` 时 `cycle === 0`，`i % cycle` 会产生除零（`NaN`），因此仍必须先特判直接返回 `s`。
