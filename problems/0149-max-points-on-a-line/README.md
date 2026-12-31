# 149. 直线上最多的点数（Max Points on a Line）

- **难度**：困难（Hard）
- **标签**：几何、数组、哈希表、数学、最大公约数、欧几里得算法
- **题面来源**：力扣中国站 leetcode.cn
- **原题链接**：https://leetcode.cn/problems/max-points-on-a-line/

## 题目描述

给你一个数组 `points` ，其中 `points[i] = [x_i, y_i]` 表示 **X-Y** 平面上的一个点。求最多有多少个点在同一条直线上。

## 示例

**示例 1：**

![](https://assets.leetcode.com/uploads/2021/02/25/plane1.jpg)

```
输入：points = [[1,1],[2,2],[3,3]]
输出：3
```

**示例 2：**

![](https://assets.leetcode.com/uploads/2021/02/25/plane2.jpg)

```
输入：points = [[1,1],[3,2],[5,3],[4,1],[2,3],[1,4]]
输出：4
```

## 提示

- `1 <= points.length <= 300`
- `points[i].length == 2`
- `-10^4 <= x_i, y_i <= 10^4`
- `points` 中的所有点 **互不相同**
