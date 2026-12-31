# 111. 二叉树的最小深度（Minimum Depth of Binary Tree）

- **难度**：简单（Easy）
- **标签**：树、深度优先搜索、广度优先搜索、二叉树
- **题面来源**：力扣中国站 leetcode.cn
- **原题链接**：https://leetcode.cn/problems/minimum-depth-of-binary-tree/

## 题目描述

给定一个二叉树，找出其最小深度。

最小深度是从根节点到最近叶子节点的最短路径上的节点数量。

**说明：**叶子节点是指没有子节点的节点。

## 示例

**示例 1：**

![](https://assets.leetcode.com/uploads/2020/10/12/ex_depth.jpg)

```
输入：root = [3,9,20,null,null,15,7]
输出：2
```

**示例 2：**

```
输入：root = [2,null,3,null,4,null,5,null,6]
输出：5
```

## 提示

- 树中节点数的范围在 `[0, 10^5]` 内
- `-1000 <= Node.val <= 1000`
