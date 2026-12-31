# 119. 杨辉三角 II（Pascal's Triangle II）

- **难度**：简单（Easy）
- **标签**：数组、动态规划
- **题面来源**：力扣中国站 leetcode.cn
- **原题链接**：https://leetcode.cn/problems/pascals-triangle-ii/

## 题目描述

给定一个非负索引 `rowIndex`，返回「杨辉三角」的第 `rowIndex`行。

在「杨辉三角」中，每个数是它左上方和右上方的数的和。

![](https://pic.leetcode.cn/1626927345-DZmfxB-PascalTriangleAnimated2.gif)

## 示例

**示例 1:**

```
输入: rowIndex = 3
输出: [1,3,3,1]
```

**示例 2:**

```
输入: rowIndex = 0
输出: [1]
```

**示例 3:**

```
输入: rowIndex = 1
输出: [1,1]
```

## 提示

- `0 <= rowIndex <= 33`

## 进阶

你可以优化你的算法到 `O(rowIndex)` 空间复杂度吗？
