# LeetCode

用于存储练习的代码，积累成长。

## 仓库内容

| 路径 | 说明 |
| --- | --- |
| `1`–`5` | 根目录按题号命名的练习文件，当前仅 `1` 有内容（C# 版两数之和），`2`–`5` 为占位 |
| `problems/` | 题号 1–200 的题面档案，一题一目录 |

## 题面档案

目录命名为 `problems/<四位题号>-<英文 slug>/README.md`，例如 [problems/0001-two-sum](problems/0001-two-sum/README.md)。
每题页面统一包含：题号与标题、难度、标签、题面来源、原题链接，以及题目描述、示例、提示（即题目约束/Constraints）、进阶（原题有该段时）。

- 范围：题号 1–200，共 200 题（简单 49 题、中等 118 题、困难 33 题）。
- 来源：力扣中国站 `leetcode.cn` 的公开 GraphQL 接口（`question` 字段），抓取时间 2026-12-31；正文取 `translatedContent`，即官方中文题面。
- 中文缺失时的处理：若中文站未提供正文，则回退到英文站 `leetcode.com` 并标注来源；本次 200 题中 192 题均取到中文正文，无需回退。
- 抓取不到的题：156、157、158、159、161、163、170、186 共 8 题为 LeetCode 会员专享题（Paid Only），中英文站公开接口返回的正文均为空，页面仅保留题号、标题、难度、标签与官方链接，并明确标注缺失原因。
- 图片与代码块：题面中的插图保留官方图床原始链接，示例与表格按原题排版转为等宽代码块，避免排版错位。
- 版权：题面文字与图片版权归 LeetCode / 力扣所有，此处仅作个人学习与复习用途。

## 使用限制

仓库目前没有 `src/`、`tests/`、`.csproj` 或 CI 配置，题解文件本身也没有 `.cs` 扩展名，因此无法直接 `dotnet build` / `dotnet run`。
如需运行根目录的 C# 解法，需要自行新建控制台项目并把代码复制进去（.NET 6.0+ 可用）。`problems/` 下只有题面文档，不含可执行代码。

## 索引（1–200）

| # | 题目 | 难度 | 标签 |
| --- | --- | --- | --- |
| 1 | [两数之和](problems/0001-two-sum/README.md) | 简单 | 数组、哈希表 |
| 2 | [两数相加](problems/0002-add-two-numbers/README.md) | 中等 | 递归、链表、数学 |
| 3 | [无重复字符的最长子串](problems/0003-longest-substring-without-repeating-characters/README.md) | 中等 | 哈希表、字符串、滑动窗口 |
| 4 | [寻找两个正序数组的中位数](problems/0004-median-of-two-sorted-arrays/README.md) | 困难 | 数组、二分查找、分治 |
| 5 | [最长回文子串](problems/0005-longest-palindromic-substring/README.md) | 中等 | 双指针、字符串、动态规划、Manacher 算法 |
| 6 | [Z 字形变换](problems/0006-zigzag-conversion/README.md) | 中等 | 字符串 |
| 7 | [整数反转](problems/0007-reverse-integer/README.md) | 中等 | 数学 |
| 8 | [字符串转换整数 (atoi)](problems/0008-string-to-integer-atoi/README.md) | 中等 | 字符串 |
| 9 | [回文数](problems/0009-palindrome-number/README.md) | 简单 | 数学 |
| 10 | [正则表达式匹配](problems/0010-regular-expression-matching/README.md) | 困难 | 递归、字符串、动态规划 |
| 11 | [盛最多水的容器](problems/0011-container-with-most-water/README.md) | 中等 | 贪心、数组、双指针 |
| 12 | [整数转罗马数字](problems/0012-integer-to-roman/README.md) | 中等 | 哈希表、数学、字符串 |
| 13 | [罗马数字转整数](problems/0013-roman-to-integer/README.md) | 简单 | 哈希表、数学、字符串 |
| 14 | [最长公共前缀](problems/0014-longest-common-prefix/README.md) | 简单 | 字典树、数组、字符串 |
| 15 | [三数之和](problems/0015-3sum/README.md) | 中等 | 数组、双指针、排序 |
| 16 | [最接近的三数之和](problems/0016-3sum-closest/README.md) | 中等 | 数组、双指针、排序 |
| 17 | [电话号码的字母组合](problems/0017-letter-combinations-of-a-phone-number/README.md) | 中等 | 哈希表、字符串、回溯 |
| 18 | [四数之和](problems/0018-4sum/README.md) | 中等 | 数组、双指针、排序 |
| 19 | [删除链表的倒数第 N 个结点](problems/0019-remove-nth-node-from-end-of-list/README.md) | 中等 | 链表、双指针 |
| 20 | [有效的括号](problems/0020-valid-parentheses/README.md) | 简单 | 栈、字符串、括号序列 |
| 21 | [合并两个有序链表](problems/0021-merge-two-sorted-lists/README.md) | 简单 | 递归、链表 |
| 22 | [括号生成](problems/0022-generate-parentheses/README.md) | 中等 | 字符串、动态规划、回溯、括号序列 |
| 23 | [合并 K 个升序链表](problems/0023-merge-k-sorted-lists/README.md) | 困难 | 链表、分治、堆（优先队列）、归并排序、锦标赛排序 |
| 24 | [两两交换链表中的节点](problems/0024-swap-nodes-in-pairs/README.md) | 中等 | 递归、链表 |
| 25 | [K 个一组翻转链表](problems/0025-reverse-nodes-in-k-group/README.md) | 困难 | 递归、链表 |
| 26 | [删除有序数组中的重复项](problems/0026-remove-duplicates-from-sorted-array/README.md) | 简单 | 数组、双指针 |
| 27 | [移除元素](problems/0027-remove-element/README.md) | 简单 | 数组、双指针 |
| 28 | [找出字符串中第一个匹配项的下标](problems/0028-find-the-index-of-the-first-occurrence-in-a-string/README.md) | 简单 | 双指针、字符串、字符串匹配、KMP 算法、Boyer–Moore 算法、扩展 KMP |
| 29 | [两数相除](problems/0029-divide-two-integers/README.md) | 中等 | 位运算、数学 |
| 30 | [串联所有单词的子串](problems/0030-substring-with-concatenation-of-all-words/README.md) | 困难 | 哈希表、字符串、滑动窗口 |
| 31 | [下一个排列](problems/0031-next-permutation/README.md) | 中等 | 数组、双指针 |
| 32 | [最长有效括号](problems/0032-longest-valid-parentheses/README.md) | 困难 | 栈、字符串、动态规划、括号序列 |
| 33 | [搜索旋转排序数组](problems/0033-search-in-rotated-sorted-array/README.md) | 中等 | 数组、二分查找 |
| 34 | [在排序数组中查找元素的第一个和最后一个位置](problems/0034-find-first-and-last-position-of-element-in-sorted-array/README.md) | 中等 | 数组、二分查找 |
| 35 | [搜索插入位置](problems/0035-search-insert-position/README.md) | 简单 | 数组、二分查找 |
| 36 | [有效的数独](problems/0036-valid-sudoku/README.md) | 中等 | 数组、哈希表、矩阵 |
| 37 | [解数独](problems/0037-sudoku-solver/README.md) | 困难 | 数组、哈希表、回溯、矩阵、X 算法、舞蹈链 |
| 38 | [外观数列](problems/0038-count-and-say/README.md) | 中等 | 字符串 |
| 39 | [组合总和](problems/0039-combination-sum/README.md) | 中等 | 数组、回溯 |
| 40 | [组合总和 II](problems/0040-combination-sum-ii/README.md) | 中等 | 数组、回溯 |
| 41 | [缺失的第一个正数](problems/0041-first-missing-positive/README.md) | 困难 | 数组、哈希表 |
| 42 | [接雨水](problems/0042-trapping-rain-water/README.md) | 困难 | 栈、数组、双指针、动态规划、单调栈 |
| 43 | [字符串相乘](problems/0043-multiply-strings/README.md) | 中等 | 数学、字符串、模拟 |
| 44 | [通配符匹配](problems/0044-wildcard-matching/README.md) | 困难 | 贪心、递归、字符串、动态规划 |
| 45 | [跳跃游戏 II](problems/0045-jump-game-ii/README.md) | 中等 | 贪心、数组、动态规划 |
| 46 | [全排列](problems/0046-permutations/README.md) | 中等 | 数组、回溯 |
| 47 | [全排列 II](problems/0047-permutations-ii/README.md) | 中等 | 数组、回溯、排序 |
| 48 | [旋转图像](problems/0048-rotate-image/README.md) | 中等 | 数组、数学、矩阵 |
| 49 | [字母异位词分组](problems/0049-group-anagrams/README.md) | 中等 | 数组、哈希表、字符串、排序 |
| 50 | [Pow(x, n)](problems/0050-powx-n/README.md) | 中等 | 递归、数学 |
| 51 | [N 皇后](problems/0051-n-queens/README.md) | 困难 | 数组、回溯、X 算法 |
| 52 | [N 皇后 II](problems/0052-n-queens-ii/README.md) | 困难 | 回溯、X 算法 |
| 53 | [最大子数组和](problems/0053-maximum-subarray/README.md) | 中等 | 数组、分治、动态规划 |
| 54 | [螺旋矩阵](problems/0054-spiral-matrix/README.md) | 中等 | 数组、矩阵、模拟 |
| 55 | [跳跃游戏](problems/0055-jump-game/README.md) | 中等 | 贪心、数组、动态规划 |
| 56 | [合并区间](problems/0056-merge-intervals/README.md) | 中等 | 数组、排序、快速排序 |
| 57 | [插入区间](problems/0057-insert-interval/README.md) | 中等 | 数组 |
| 58 | [最后一个单词的长度](problems/0058-length-of-last-word/README.md) | 简单 | 字符串 |
| 59 | [螺旋矩阵 II](problems/0059-spiral-matrix-ii/README.md) | 中等 | 数组、矩阵、模拟 |
| 60 | [排列序列](problems/0060-permutation-sequence/README.md) | 困难 | 递归、数学 |
| 61 | [旋转链表](problems/0061-rotate-list/README.md) | 中等 | 链表、双指针 |
| 62 | [不同路径](problems/0062-unique-paths/README.md) | 中等 | 数学、动态规划、组合数学 |
| 63 | [不同路径 II](problems/0063-unique-paths-ii/README.md) | 中等 | 数组、动态规划、矩阵 |
| 64 | [最小路径和](problems/0064-minimum-path-sum/README.md) | 中等 | 数组、动态规划、矩阵 |
| 65 | [有效数字](problems/0065-valid-number/README.md) | 困难 | 字符串 |
| 66 | [加一](problems/0066-plus-one/README.md) | 简单 | 数组、数学 |
| 67 | [二进制求和](problems/0067-add-binary/README.md) | 中等 | 位运算、数学、字符串、模拟 |
| 68 | [文本左右对齐](problems/0068-text-justification/README.md) | 困难 | 数组、字符串、模拟 |
| 69 | [x 的平方根 ](problems/0069-sqrtx/README.md) | 简单 | 数学、二分查找、牛顿迭代法 |
| 70 | [爬楼梯](problems/0070-climbing-stairs/README.md) | 简单 | 记忆化搜索、数学、动态规划 |
| 71 | [简化路径](problems/0071-simplify-path/README.md) | 中等 | 栈、字符串 |
| 72 | [编辑距离](problems/0072-edit-distance/README.md) | 中等 | 字符串、动态规划 |
| 73 | [矩阵置零](problems/0073-set-matrix-zeroes/README.md) | 中等 | 数组、哈希表、矩阵 |
| 74 | [搜索二维矩阵](problems/0074-search-a-2d-matrix/README.md) | 中等 | 数组、二分查找、矩阵 |
| 75 | [颜色分类](problems/0075-sort-colors/README.md) | 中等 | 数组、双指针、冒泡排序、排序、快速排序 |
| 76 | [最小覆盖子串](problems/0076-minimum-window-substring/README.md) | 困难 | 哈希表、字符串、滑动窗口 |
| 77 | [组合](problems/0077-combinations/README.md) | 中等 | 回溯 |
| 78 | [子集](problems/0078-subsets/README.md) | 中等 | 位运算、数组、回溯 |
| 79 | [单词搜索](problems/0079-word-search/README.md) | 中等 | 深度优先搜索、数组、字符串、回溯、矩阵 |
| 80 | [删除有序数组中的重复项 II](problems/0080-remove-duplicates-from-sorted-array-ii/README.md) | 中等 | 数组、双指针 |
| 81 | [搜索旋转排序数组 II](problems/0081-search-in-rotated-sorted-array-ii/README.md) | 中等 | 数组、二分查找 |
| 82 | [删除排序链表中的重复元素 II](problems/0082-remove-duplicates-from-sorted-list-ii/README.md) | 中等 | 链表、双指针 |
| 83 | [删除排序链表中的重复元素](problems/0083-remove-duplicates-from-sorted-list/README.md) | 简单 | 链表 |
| 84 | [柱状图中最大的矩形](problems/0084-largest-rectangle-in-histogram/README.md) | 困难 | 栈、数组、单调栈、区间最值查询 |
| 85 | [最大矩形](problems/0085-maximal-rectangle/README.md) | 困难 | 栈、数组、动态规划、矩阵、单调栈 |
| 86 | [分隔链表](problems/0086-partition-list/README.md) | 中等 | 链表、双指针 |
| 87 | [扰乱字符串](problems/0087-scramble-string/README.md) | 困难 | 字符串、动态规划 |
| 88 | [合并两个有序数组](problems/0088-merge-sorted-array/README.md) | 简单 | 数组、双指针、排序 |
| 89 | [格雷编码](problems/0089-gray-code/README.md) | 中等 | 位运算、数学、回溯 |
| 90 | [子集 II](problems/0090-subsets-ii/README.md) | 中等 | 位运算、数组、回溯 |
| 91 | [解码方法](problems/0091-decode-ways/README.md) | 中等 | 字符串、动态规划 |
| 92 | [反转链表 II](problems/0092-reverse-linked-list-ii/README.md) | 中等 | 链表 |
| 93 | [复原 IP 地址](problems/0093-restore-ip-addresses/README.md) | 中等 | 字符串、回溯 |
| 94 | [二叉树的中序遍历](problems/0094-binary-tree-inorder-traversal/README.md) | 简单 | 栈、树、深度优先搜索、二叉树 |
| 95 | [不同的二叉搜索树 II](problems/0095-unique-binary-search-trees-ii/README.md) | 中等 | 树、二叉搜索树、动态规划、回溯、二叉树 |
| 96 | [不同的二叉搜索树](problems/0096-unique-binary-search-trees/README.md) | 中等 | 树、二叉搜索树、数学、动态规划、二叉树 |
| 97 | [交错字符串](problems/0097-interleaving-string/README.md) | 中等 | 字符串、动态规划 |
| 98 | [验证二叉搜索树](problems/0098-validate-binary-search-tree/README.md) | 中等 | 树、深度优先搜索、二叉搜索树、二叉树 |
| 99 | [恢复二叉搜索树](problems/0099-recover-binary-search-tree/README.md) | 中等 | 树、深度优先搜索、二叉搜索树、二叉树 |
| 100 | [相同的树](problems/0100-same-tree/README.md) | 简单 | 树、深度优先搜索、广度优先搜索、二叉树 |
| 101 | [对称二叉树](problems/0101-symmetric-tree/README.md) | 简单 | 树、深度优先搜索、广度优先搜索、二叉树 |
| 102 | [二叉树的层序遍历](problems/0102-binary-tree-level-order-traversal/README.md) | 中等 | 树、广度优先搜索、二叉树 |
| 103 | [二叉树的锯齿形层序遍历](problems/0103-binary-tree-zigzag-level-order-traversal/README.md) | 中等 | 树、广度优先搜索、二叉树 |
| 104 | [二叉树的最大深度](problems/0104-maximum-depth-of-binary-tree/README.md) | 简单 | 树、深度优先搜索、广度优先搜索、二叉树 |
| 105 | [从前序与中序遍历序列构造二叉树](problems/0105-construct-binary-tree-from-preorder-and-inorder-traversal/README.md) | 中等 | 树、数组、哈希表、分治、二叉树 |
| 106 | [从中序与后序遍历序列构造二叉树](problems/0106-construct-binary-tree-from-inorder-and-postorder-traversal/README.md) | 中等 | 树、数组、哈希表、分治、二叉树 |
| 107 | [二叉树的层序遍历 II](problems/0107-binary-tree-level-order-traversal-ii/README.md) | 中等 | 树、广度优先搜索、二叉树 |
| 108 | [将有序数组转换为二叉搜索树](problems/0108-convert-sorted-array-to-binary-search-tree/README.md) | 简单 | 树、二叉搜索树、数组、分治、二叉树 |
| 109 | [有序链表转换二叉搜索树](problems/0109-convert-sorted-list-to-binary-search-tree/README.md) | 中等 | 树、二叉搜索树、链表、分治、二叉树 |
| 110 | [平衡二叉树](problems/0110-balanced-binary-tree/README.md) | 简单 | 树、深度优先搜索、二叉树 |
| 111 | [二叉树的最小深度](problems/0111-minimum-depth-of-binary-tree/README.md) | 简单 | 树、深度优先搜索、广度优先搜索、二叉树 |
| 112 | [路径总和](problems/0112-path-sum/README.md) | 简单 | 树、深度优先搜索、广度优先搜索、二叉树 |
| 113 | [路径总和 II](problems/0113-path-sum-ii/README.md) | 中等 | 树、深度优先搜索、回溯、二叉树 |
| 114 | [二叉树展开为链表](problems/0114-flatten-binary-tree-to-linked-list/README.md) | 中等 | 栈、树、深度优先搜索、链表、二叉树 |
| 115 | [不同的子序列](problems/0115-distinct-subsequences/README.md) | 困难 | 字符串、动态规划 |
| 116 | [填充每个节点的下一个右侧节点指针](problems/0116-populating-next-right-pointers-in-each-node/README.md) | 中等 | 树、深度优先搜索、广度优先搜索、链表、二叉树 |
| 117 | [填充每个节点的下一个右侧节点指针 II](problems/0117-populating-next-right-pointers-in-each-node-ii/README.md) | 中等 | 树、深度优先搜索、广度优先搜索、链表、二叉树 |
| 118 | [杨辉三角](problems/0118-pascals-triangle/README.md) | 简单 | 数组、动态规划 |
| 119 | [杨辉三角 II](problems/0119-pascals-triangle-ii/README.md) | 简单 | 数组、动态规划 |
| 120 | [三角形最小路径和](problems/0120-triangle/README.md) | 中等 | 数组、动态规划 |
| 121 | [买卖股票的最佳时机](problems/0121-best-time-to-buy-and-sell-stock/README.md) | 简单 | 数组、动态规划 |
| 122 | [买卖股票的最佳时机 II](problems/0122-best-time-to-buy-and-sell-stock-ii/README.md) | 中等 | 贪心、数组、动态规划 |
| 123 | [买卖股票的最佳时机 III](problems/0123-best-time-to-buy-and-sell-stock-iii/README.md) | 困难 | 数组、动态规划 |
| 124 | [二叉树中的最大路径和](problems/0124-binary-tree-maximum-path-sum/README.md) | 困难 | 树、深度优先搜索、动态规划、二叉树、树形 DP |
| 125 | [验证回文串](problems/0125-valid-palindrome/README.md) | 简单 | 双指针、字符串 |
| 126 | [单词接龙 II](problems/0126-word-ladder-ii/README.md) | 困难 | 广度优先搜索、哈希表、字符串、回溯、双向搜索 |
| 127 | [单词接龙](problems/0127-word-ladder/README.md) | 困难 | 广度优先搜索、哈希表、字符串、双向搜索 |
| 128 | [最长连续序列](problems/0128-longest-consecutive-sequence/README.md) | 中等 | 并查集、数组、哈希表 |
| 129 | [求根节点到叶节点数字之和](problems/0129-sum-root-to-leaf-numbers/README.md) | 中等 | 树、深度优先搜索、二叉树 |
| 130 | [被围绕的区域](problems/0130-surrounded-regions/README.md) | 中等 | 深度优先搜索、广度优先搜索、并查集、数组、矩阵 |
| 131 | [分割回文串](problems/0131-palindrome-partitioning/README.md) | 中等 | 字符串、动态规划、回溯 |
| 132 | [分割回文串 II](problems/0132-palindrome-partitioning-ii/README.md) | 困难 | 字符串、动态规划 |
| 133 | [克隆图](problems/0133-clone-graph/README.md) | 中等 | 深度优先搜索、广度优先搜索、图、哈希表 |
| 134 | [加油站](problems/0134-gas-station/README.md) | 中等 | 贪心、数组 |
| 135 | [分发糖果](problems/0135-candy/README.md) | 困难 | 贪心、数组 |
| 136 | [只出现一次的数字](problems/0136-single-number/README.md) | 简单 | 位运算、数组 |
| 137 | [只出现一次的数字 II](problems/0137-single-number-ii/README.md) | 中等 | 位运算、数组 |
| 138 | [随机链表的复制](problems/0138-copy-list-with-random-pointer/README.md) | 中等 | 哈希表、链表 |
| 139 | [单词拆分](problems/0139-word-break/README.md) | 中等 | 字典树、记忆化搜索、数组、哈希表、字符串、动态规划、暴力搜索 |
| 140 | [单词拆分 II](problems/0140-word-break-ii/README.md) | 困难 | 字典树、记忆化搜索、数组、哈希表、字符串、动态规划、回溯 |
| 141 | [环形链表](problems/0141-linked-list-cycle/README.md) | 简单 | 哈希表、链表、双指针、Floyd 判圈算法 |
| 142 | [环形链表 II](problems/0142-linked-list-cycle-ii/README.md) | 中等 | 哈希表、链表、双指针、Floyd 判圈算法 |
| 143 | [重排链表](problems/0143-reorder-list/README.md) | 中等 | 栈、递归、链表、双指针 |
| 144 | [二叉树的前序遍历](problems/0144-binary-tree-preorder-traversal/README.md) | 简单 | 栈、树、深度优先搜索、二叉树 |
| 145 | [二叉树的后序遍历](problems/0145-binary-tree-postorder-traversal/README.md) | 简单 | 栈、树、深度优先搜索、二叉树 |
| 146 | [LRU 缓存](problems/0146-lru-cache/README.md) | 中等 | 设计、哈希表、链表、双向链表 |
| 147 | [对链表进行插入排序](problems/0147-insertion-sort-list/README.md) | 中等 | 链表、排序 |
| 148 | [排序链表](problems/0148-sort-list/README.md) | 中等 | 链表、双指针、分治、排序、归并排序 |
| 149 | [直线上最多的点数](problems/0149-max-points-on-a-line/README.md) | 困难 | 几何、数组、哈希表、数学、最大公约数、欧几里得算法 |
| 150 | [逆波兰表达式求值](problems/0150-evaluate-reverse-polish-notation/README.md) | 中等 | 栈、数组、数学 |
| 151 | [反转字符串中的单词](problems/0151-reverse-words-in-a-string/README.md) | 中等 | 双指针、字符串 |
| 152 | [乘积最大子数组](problems/0152-maximum-product-subarray/README.md) | 中等 | 数组、动态规划 |
| 153 | [寻找旋转排序数组中的最小值](problems/0153-find-minimum-in-rotated-sorted-array/README.md) | 中等 | 数组、二分查找 |
| 154 | [寻找旋转排序数组中的最小值 II](problems/0154-find-minimum-in-rotated-sorted-array-ii/README.md) | 困难 | 数组、二分查找 |
| 155 | [最小栈](problems/0155-min-stack/README.md) | 中等 | 栈、设计 |
| 156 | [上下翻转二叉树](problems/0156-binary-tree-upside-down/README.md) | 中等 | 树、深度优先搜索、二叉树 |
| 157 | [用 Read4 读取 N 个字符](problems/0157-read-n-characters-given-read4/README.md) | 简单 | 数组、交互、模拟 |
| 158 | [用 Read4 读取 N 个字符 II - 多次调用](problems/0158-read-n-characters-given-read4-ii-call-multiple-times/README.md) | 困难 | 数组、交互、模拟 |
| 159 | [至多包含两个不同字符的最长子串](problems/0159-longest-substring-with-at-most-two-distinct-characters/README.md) | 中等 | 哈希表、字符串、滑动窗口 |
| 160 | [相交链表](problems/0160-intersection-of-two-linked-lists/README.md) | 简单 | 哈希表、链表、双指针 |
| 161 | [相隔为 1 的编辑距离](problems/0161-one-edit-distance/README.md) | 中等 | 双指针、字符串 |
| 162 | [寻找峰值](problems/0162-find-peak-element/README.md) | 中等 | 数组、二分查找 |
| 163 | [缺失的区间](problems/0163-missing-ranges/README.md) | 简单 | 数组 |
| 164 | [最大间距](problems/0164-maximum-gap/README.md) | 中等 | 数组、桶排序、基数排序、排序、抽屉原理 |
| 165 | [比较版本号](problems/0165-compare-version-numbers/README.md) | 中等 | 双指针、字符串 |
| 166 | [分数到小数](problems/0166-fraction-to-recurring-decimal/README.md) | 中等 | 哈希表、数学、字符串 |
| 167 | [两数之和 II - 输入有序数组](problems/0167-two-sum-ii-input-array-is-sorted/README.md) | 中等 | 数组、双指针、二分查找 |
| 168 | [Excel 表列名称](problems/0168-excel-sheet-column-title/README.md) | 简单 | 数学、字符串 |
| 169 | [多数元素](problems/0169-majority-element/README.md) | 简单 | 数组、哈希表、分治、计数、排序、摩尔投票算法 |
| 170 | [两数之和 III - 数据结构设计](problems/0170-two-sum-iii-data-structure-design/README.md) | 简单 | 设计、数组、哈希表、双指针、数据流 |
| 171 | [Excel 表列序号](problems/0171-excel-sheet-column-number/README.md) | 简单 | 数学、字符串 |
| 172 | [阶乘后的零](problems/0172-factorial-trailing-zeroes/README.md) | 中等 | 数学 |
| 173 | [二叉搜索树迭代器](problems/0173-binary-search-tree-iterator/README.md) | 中等 | 栈、树、设计、二叉搜索树、二叉树、迭代器 |
| 174 | [地下城游戏](problems/0174-dungeon-game/README.md) | 困难 | 数组、动态规划、矩阵 |
| 175 | [组合两个表](problems/0175-combine-two-tables/README.md) | 简单 | 数据库 |
| 176 | [第二高的薪水](problems/0176-second-highest-salary/README.md) | 中等 | 数据库 |
| 177 | [第N高的薪水](problems/0177-nth-highest-salary/README.md) | 中等 | 数据库 |
| 178 | [分数排名](problems/0178-rank-scores/README.md) | 中等 | 数据库 |
| 179 | [最大数](problems/0179-largest-number/README.md) | 中等 | 贪心、数组、字符串、排序 |
| 180 | [连续出现的数字](problems/0180-consecutive-numbers/README.md) | 中等 | 数据库 |
| 181 | [超过经理收入的员工](problems/0181-employees-earning-more-than-their-managers/README.md) | 简单 | 数据库 |
| 182 | [查找重复的电子邮箱](problems/0182-duplicate-emails/README.md) | 简单 | 数据库 |
| 183 | [从不订购的客户](problems/0183-customers-who-never-order/README.md) | 简单 | 数据库 |
| 184 | [部门工资最高的员工](problems/0184-department-highest-salary/README.md) | 中等 | 数据库 |
| 185 | [部门工资前三高的所有员工](problems/0185-department-top-three-salaries/README.md) | 困难 | 数据库 |
| 186 | [反转字符串中的单词 II](problems/0186-reverse-words-in-a-string-ii/README.md) | 中等 | 双指针、字符串 |
| 187 | [重复的DNA序列](problems/0187-repeated-dna-sequences/README.md) | 中等 | 位运算、哈希表、字符串、滑动窗口、哈希函数、滚动哈希、Boyer–Moore 算法、扩展 KMP |
| 188 | [买卖股票的最佳时机 IV](problems/0188-best-time-to-buy-and-sell-stock-iv/README.md) | 困难 | 数组、动态规划 |
| 189 | [轮转数组](problems/0189-rotate-array/README.md) | 中等 | 数组、数学、双指针 |
| 190 | [颠倒二进制位](problems/0190-reverse-bits/README.md) | 简单 | 位运算、分治 |
| 191 | [位1的个数](problems/0191-number-of-1-bits/README.md) | 简单 | 位运算、分治 |
| 192 | [统计词频](problems/0192-word-frequency/README.md) | 中等 | Shell 脚本 |
| 193 | [有效电话号码](problems/0193-valid-phone-numbers/README.md) | 简单 | Shell 脚本 |
| 194 | [转置文件](problems/0194-transpose-file/README.md) | 中等 | Shell 脚本 |
| 195 | [第十行](problems/0195-tenth-line/README.md) | 简单 | Shell 脚本 |
| 196 | [删除重复的电子邮箱](problems/0196-delete-duplicate-emails/README.md) | 简单 | 数据库 |
| 197 | [上升的温度](problems/0197-rising-temperature/README.md) | 简单 | 数据库 |
| 198 | [打家劫舍](problems/0198-house-robber/README.md) | 中等 | 数组、动态规划 |
| 199 | [二叉树的右视图](problems/0199-binary-tree-right-side-view/README.md) | 中等 | 树、深度优先搜索、广度优先搜索、二叉树 |
| 200 | [岛屿数量](problems/0200-number-of-islands/README.md) | 中等 | 深度优先搜索、广度优先搜索、并查集、数组、矩阵 |
