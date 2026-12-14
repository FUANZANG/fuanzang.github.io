# 反转链表 II（Reverse Linked List II）

**难度：** Medium

## 题目描述

给你一个单链表的头节点 `head`，以及两个整数 `left` 和 `right`，其中 `left <= right`。请你反转从位置 `left` 到位置 `right` 的节点，返回反转后的链表。

### 约束条件

- 链表中节点的数目为 `n`
- `1 <= n <= 500`
- `-500 <= Node.val <= 500`
- `1 <= left <= right <= n`

## 示例

**示例 1：**

```
输入：head = [1,2,3,4,5], left = 2, right = 4
输出：[1,4,3,2,5]
```

**示例 2：**

```
输入：head = [5], left = 1, right = 1
输出：[5]
```

## 提示 / 解题思路

- **dummy 节点处理 `left = 1`**：当 `left = 1` 时头节点本身要参与反转，`head` 指针会失效。在 `head` 前挂一个哨兵节点 `dummy`，之后统一操作 `dummy` 即可，无需特判。
- **定位反转段的前驱**：从 `dummy` 出发走 `left - 1` 步，`prev` 停在第 `left` 个节点的前面，`prev.next`（记为 `start`）是反转段的第一个节点。
- **一趟「头插法」反转**（Follow up 要求）：`start` 保持不动（它最终是反转段的尾节点），把 `start` 后面的节点逐个摘出、插到 `prev` 后面，共 `right - left` 次：

  ```
  1 -> 2 -> 3 -> 4 -> 5    (prev=1, start=2, left=2, right=4)
  1 -> 3 -> 2 -> 4 -> 5
  1 -> 4 -> 3 -> 2 -> 5
  ```

- **边界**：`left = right` 时循环 0 次，链表原样返回；`right` 越界由约束保证不会发生。
- 另一种做法是记录反转段四个边界节点后做经典三指针子表反转再重连，但头插法只需两个指针，代码更短。

## 解法

用哨兵节点统一边界，对反转段做一趟头插法（每次把 `start` 后的节点插到 `prev` 后面）。

```javascript
/**
 * Definition for singly-linked list.
 */
function ListNode(val, next) {
  this.val = val === undefined ? 0 : val;
  this.next = next === undefined ? null : next;
}

/**
 * @param {ListNode} head
 * @param {number} left
 * @param {number} right
 * @return {ListNode}
 */
const reverseBetween = (head, left, right) => {
  // 哨兵节点：left = 1 时头节点参与反转，统一操作 dummy 即可
  const dummy = new ListNode(0, head);
  // prev：第 left 个节点的前驱
  let prev = dummy;
  for (let i = 0; i < left - 1; i++) {
    prev = prev.next;
  }
  // start：反转段第一个节点，反转完成后变成该段尾节点，始终不动
  const start = prev.next;
  // 头插法：把 start 后面的节点逐个插到 prev 后面，共 right - left 次
  for (let i = 0; i < right - left; i++) {
    const then = start.next;
    start.next = then.next;
    then.next = prev.next;
    prev.next = then;
  }
  return dummy.next;
};

// 辅助：数组转链表
const arrayToList = (arr) => {
  let dummy = new ListNode(0);
  let curr = dummy;
  for (const v of arr) {
    curr.next = new ListNode(v);
    curr = curr.next;
  }
  return dummy.next;
};

// 辅助：链表转数组（便于 console.log 输出）
const listToArray = (head) => {
  const result = [];
  while (head) {
    result.push(head.val);
    head = head.next;
  }
  return result;
};

// 验证
console.log(listToArray(reverseBetween(arrayToList([1, 2, 3, 4, 5]), 2, 4))); // [1, 4, 3, 2, 5]
console.log(listToArray(reverseBetween(arrayToList([5]), 1, 1))); // [5]
```

- **时间复杂度：** O(n)
- **空间复杂度：** O(1)

## 补充

- 相关题目：[反转链表](./reverse-linked-list.md)（整表反转，本题基础）；变形题「25. K 个一组翻转链表」（Reverse Nodes in k-Group）可把本题的区间反转按固定长度滚动。
- 进阶挑战：用同样的「哨兵 + 反转子段」思路解决 [回文链表](./palindrome-linked-list.md) 的 O(1) 空间变体（找中点、反转后半段、逐节点比较）。
