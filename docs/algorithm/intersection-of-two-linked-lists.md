# 相交链表（Intersection of Two Linked Lists）

**难度：** Easy

## 题目描述

给定两个单链表的头节点 `headA` 和 `headB`，请你找出并返回两个单链表相交的起始节点。如果两个链表没有相交，则返回 `null`。

题目保证这整个链表结构是一个「Y」形结构（无环）：两个链表从某节点开始共享同一段尾巴，也可能完全不相交。

### 约束条件

- 如果两个链表没有交点，题目答案为 `null`。
- 在返回答案后，链表必须保持其原始结构。
- 方案应尽量在 O(n) 时间、O(1) 额外内存内完成。
- 注意「相交」按节点引用判断而非按值判断：共用的是同一批后续节点，节点值可以恰好相同。

## 示例

示例 1：

```
输入：intersectVal = 8, listA = [4,1,8,4,5], listB = [5,0,1,8,4,5], skipA = 2, skipB = 3
输出：相交的节点为值 = 8 的节点
解释：相交节点的值为 8。从 A 的头开始读，得到 [4,1,8,4,5]；从 B 的头开始读，得到 [5,0,1,8,4,5]。A 中交点前有 2 个节点，B 中交点前有 3 个节点。
```

示例 2：

```
输入：intersectVal = 2, listA = [0,9,1,2,4], listB = [3,2,4], skipA = 3, skipB = 1
输出：相交的节点为值 = 2 的节点
解释：相交节点的值为 2。A 中交点前有 3 个节点，B 中交点前有 1 个节点。
```

示例 3：

```
输入：intersectVal = 0, listA = [2,6,4], listB = [1,5], skipA = 3, skipB = 2
输出：null
解释：两个链表不相交，因此返回 null。
```

## 提示 / 解题思路

- **朴素做法**：把链表 A 的所有节点放进 Set，再遍历 B 找第一个落在 Set 里的节点。时间 O(m+n)，空间 O(m)——不满足 O(1) 空间要求。
- **双指针（推荐）**：两个指针 `pA`、`pB` 分别从 `headA`、`headB` 出发，走到尾后「切换」到对方链表的头继续走。
- **关键直觉**：设 A 独有段长 m、B 独有段长 n、公共尾段长 k。`pA` 走的路径是「A 全程 + B 独有段」= m + k + n，`pB` 走的是「B 全程 + A 独有段」= n + k + m，两者路程相等。若有交点，它们在走完自己链表独有段、进入公共段时恰好对齐在交点相遇；若没有交点，则 m+n+k 步后同时走到 `null`（此时 k=0，两指针同时为 null 也相等），循环自然结束。
- 伪代码：

  ```
  while pA !== pB:
      pA = pA ? pA.next : headB
      pB = pB ? pB.next : headA
  return pA
  ```

## 解法

双指针：`pA`、`pB` 走到尾就切到对方链表的头继续走，两指针路程相等，第一次相遇点即为交点节点；无交点时两者同时到达 `null`，返回 `null`。

```javascript
function ListNode(val, next = null) {
  this.val = val;
  this.next = next;
}

/**
 * @param {ListNode} headA
 * @param {ListNode} headB
 * @return {ListNode}
 */
const getIntersectionNode = (headA, headB) => {
  let pA = headA;
  let pB = headB;
  while (pA !== pB) {
    pA = pA === null ? headB : pA.next;
    pB = pB === null ? headA : pB.next;
  }
  return pA;
};

// 测试辅助：从数组尾部往前建链表，返回头节点
const buildList = (arr) => {
  let head = null;
  for (let i = arr.length - 1; i >= 0; i--) {
    head = new ListNode(arr[i], head);
  }
  return head;
};

// 示例 1：A = [4,1,8,4,5]，B = [5,0,1,8,4,5]，交点节点值 8
const shared1 = buildList([8, 4, 5]);
const headA1 = buildList([4, 1]);
headA1.next = shared1;
const headB1 = buildList([5, 0, 1]);
headB1.next = shared1;
console.log(getIntersectionNode(headA1, headB1).val) // 8

// 示例 2：A = [0,9,1,2,4]，B = [3,2,4]，交点节点值 2
const shared2 = buildList([2, 4]);
const headA2 = buildList([0, 9, 1]);
headA2.next = shared2;
const headB2 = buildList([3]);
headB2.next = shared2;
console.log(getIntersectionNode(headA2, headB2).val) // 2

// 示例 3：两个链表不相交
console.log(getIntersectionNode(buildList([2, 6, 4]), buildList([1, 5]))) // null
```

- **时间复杂度：** O(m + n)
- **空间复杂度：** O(1)

## 补充

- 相关题目：[环形链表（Linked List Cycle）](./linked-list-cycle.md)——同是链表双指针的经典题，思路可对照。
- 进阶挑战：用 Set 写一个 O(m + n) 时间、O(m) 空间的版本，并说明为什么双指针版本在「链表很长且几乎无交点」的场景下内存更友好。
