# 145. 二叉树的后序遍历（Binary Tree Postorder Traversal）

- **难度**：简单（Easy）
- **标签**：栈、树、深度优先搜索、二叉树
- **题面来源**：力扣中国站 leetcode.cn
- **原题链接**：https://leetcode.cn/problems/binary-tree-postorder-traversal/

## 题目描述

给你一棵二叉树的根节点 `root` ，返回其节点值的 **后序遍历**。

## 示例

**示例 1：**

**输入：**root = [1,null,2,3]

**输出：**[3,2,1]

**解释：**

![](https://assets.leetcode.com/uploads/2024/08/29/screenshot-2024-08-29-202743.png)

**示例 2：**

**输入：**root = [1,2,3,4,5,null,8,null,null,6,7,9]

**输出：**[4,6,7,5,2,9,8,3,1]

**解释：**

![](https://assets.leetcode.com/uploads/2024/08/29/tree_2.png)

**示例 3：**

**输入：**root = []

**输出：**[]

**示例 4：**

**输入：**root = [1]

**输出：**[1]

## 提示

- 树中节点的数目在范围 `[0, 100]` 内
- `-100 <= Node.val <= 100`

## 进阶

递归算法很简单，你可以通过迭代算法完成吗？
