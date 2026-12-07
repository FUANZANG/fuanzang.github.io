# 划分字母区间（Partition Labels）

**难度：** Medium

## 题目描述

给你一个字符串 `s`，我们希望把这个字符串分割成尽可能多的部分，使得每个字母最多只出现在一个部分中。例如，字符串 `"ababcc"` 可以分割为 `["abab", "cc"]`，但 `["aba", "bcc"]` 或 `["ab", "ab", "cc"]` 这样的分割是无效的。

注意：分割必须满足把所有部分按顺序拼接后，结果恰好是 `s`。

返回一个整数列表，表示这些部分的长度。

### 约束条件

- `1 <= s.length <= 500`
- `s` 只由小写英文字母组成

## 示例

**示例 1：**

```
输入：s = "ababcbacadefegdehijhklij"
输出：[9,7,8]
解释：
分割为 "ababcbaca"、"defegde"、"hijhklij"。
这是满足"每个字母最多出现在一个部分"的分割。
若分割成 "ababcbacadefegde"、"hijhklij" 则不正确，因为这样切分出的部分更少。
```

**示例 2：**

```
输入：s = "eccbbbbdec"
输出：[10]
```

## 提示 / 解题思路

1. **关键观察：** 某个字母一旦出现在当前部分中，那么这个字母的**最后一次出现位置**也必须落在同一部分内——否则该字母会被拆到两个部分里。
2. **记录最后位置：** 先遍历一遍，用一个大小为 26 的数组 `last[ch]`（或哈希表）记录每个字符的最后出现下标。
3. **贪心切割：** 再从左到右扫一遍，维护当前部分的右边界 `end = max(end, last[s[i]])`。当扫描到 `i === end` 时，说明 `[start, i]` 内所有字符的最后出现位置都不超过 `i`，可以在此切开，记录长度 `end - start + 1`，并把 `start` 移到 `i + 1`。
4. **为什么这样是"尽可能多"：** 每个切割点都是"当前所有已见字符最远边界"，再早切一定会把某个字母拆到两部分，因此这是满足约束下段数最多的唯一切法。

伪代码：

```
last[ch] = ch 在 s 中最后出现的下标（预处理）
start = 0, end = 0
for i in 0..n-1:
    end = max(end, last[s[i]])
    if i == end:
        结果加入 (end - start + 1)
        start = i + 1
return 结果
```

## 解法

一遍记录每个字符最后出现位置，再一遍贪心扫描：`i === end` 处切开。

```javascript
/**
 * @param {string} s
 * @return {number[]}
 */
const partitionLabels = (s) => {
  // 记录 26 个小写字母的最后出现下标（用数组代替哈希表，O(1) 查取）
  const last = new Array(26).fill(0)
  for (let i = 0; i < s.length; i++) {
    last[s.charCodeAt(i) - 97] = i
  }

  const res = []
  let start = 0
  let end = 0
  for (let i = 0; i < s.length; i++) {
    // 把当前段右边界扩展到"已见字符最远的最后位置"
    end = Math.max(end, last[s.charCodeAt(i) - 97])
    if (i === end) {
      // [start, i] 内所有字符的最后出现都不晚于 i，可以在此切开
      res.push(end - start + 1)
      start = i + 1
    }
  }
  return res
}

// 验证
console.log(partitionLabels("ababcbacadefegdehijhklij")) // [ 9, 7, 8 ]
console.log(partitionLabels("eccbbbbdec")) // [ 10 ]
```

- **时间复杂度：** O(n)，两遍线性扫描，每步 O(1)
- **空间复杂度：** O(1)，固定大小 26 的数组（不计输出）

## 补充

- **进阶挑战：** 若题目要求返回实际分割出的字符串数组（如 `["ababcbaca","defegde","hijhklij"]`）而非长度，只需把 `res.push(end - start + 1)` 换成 `res.push(s.slice(start, end + 1))`，其余逻辑不变。
- **相关题：** 本题是「哈希表 + 贪心切割」的典型题，"用数组/哈希记录字符位置"的思想与[至多包含 K 个不同字符的最长子串](./longest-substring-with-at-most-k-distinct-characters.md)（滑动窗口 + 哈希计数）相通。
