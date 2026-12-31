# 82. 删除排序链表中的重复元素 II（Remove Duplicates from Sorted List II）

- **难度**：中等（Medium）
- **标签**：链表、双指针
- **题面来源**：力扣中国站 leetcode.cn
- **原题链接**：https://leetcode.cn/problems/remove-duplicates-from-sorted-list-ii/

## 题目描述

给定一个 **已排序** 的链表的头节点 `head`。

删除原始链表中所有 **重复** 数字的节点，只留下 **不同** 的数字。

返回 **已排序** 的链表。

## 示例

**示例 1：**

![](https://assets.leetcode.com/uploads/2021/01/04/linkedlist1.jpg)

```
输入：head = [1,2,3,3,4,4,5]
输出：[1,2,5]
```

**示例 2：**

![](https://assets.leetcode.com/uploads/2021/01/04/linkedlist2.jpg)

```
输入：head = [1,1,1,2,3]
输出：[2,3]
```

## 提示

- 链表中节点数目在范围 `[0, 300]` 内
- `-100 <= Node.val <= 100`
- 题目数据保证链表已经按升序 **排列**
