* [Binary Search](https://www.topcoder.com/community/data-science/data-science-tutorials/binary-search/)
  * [Search Insert Index](https://leetcode.com/problems/search-insert-position/)
  * [Sqrt](https://leetcode.com/problems/sqrtx/)

   > Main Theorem: Binary search can be used if and only if for all x in S, p(x) implies p(y) for all y>x.
   
   > Lower and Higher Bounds: a closed interval which surely contains the first x for which p(x) is true
 
   > Just remember to always test your code on a two-element set where the predicate is false for the first element and true for the second.

   > Solution: Understand problem, Design a predicate, Proves main theorem works, Code up!

* Divide And Conquer
  * [MergeSort](https://www.khanacademy.org/computing/computer-science/algorithms/merge-sort/a/divide-and-conquer-algorithms)
* Backtracking
  * [Unique Path](https://leetcode.com/problems/unique-paths/)
* Sort
  * [QuickSort](http://www.sorting-algorithms.com/quick-sort)
  * [MergeSort](https://www.khanacademy.org/computing/computer-science/algorithms/merge-sort/a/divide-and-conquer-algorithms)
* Depth-First Search
  * Pre-order: enqueue before calling DFS()
  * In-order
    * [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/)
  * Post-order: enqueue after calling DFS()
  * Reverse-post-order: push stack after calling DFS()
  * Graph Reachability problem
  * Path finding problem
  * [Longest Increasing Continuous Subsequence in a matrix](http://www.lintcode.com/en/problem/longest-increasing-continuous-subsequence-ii/)
  * [Topological Sort Problem]:Reverse post-order of DFS by using a stack to memorize
  * [Directed cycle detection]:If a topological sort doesn't exist then there is a cycle.
  * Basis for harder problem: directed-euler-path, strongly-connected components
* Breadth-First Search
  * Tree Level-order Traversal: Using a FIFO Queue
  * Multiple-Source-Shortest-Paths: Enqueuing all source vertices firstly.
  * Web crawler
* Dynamic Programming: Top-Down(Memorization) vs Bottom up(Tabulation)
  * [Optimal Substructure](http://www.geeksforgeeks.org/dynamic-programming-set-2-optimal-substructure-property/)
  * [Overlapping Subproblem](http://www.geeksforgeeks.org/dynamic-programming-set-1/)
  * [Climb Stairs](https://leetcode.com/problems/climbing-stairs/)
  * Memorization: [Unique Path i](https://leetcode.com/problems/unique-paths/)
  * Tabulation: [Unique Path ii](https://leetcode.com/problems/unique-paths-ii/)
  * [Max SubArray Problem](https://leetcode.com/problems/maximum-subarray/)
     * [Kadane's algorithm](http://www.algorithmist.com/index.php/Kadane's_Algorithm)
  * [Longest increasing subsequence I](http://www.lintcode.com/en/problem/longest-increasing-continuous-subsequence/)
  * [Longest increasing subsequence II](http://www.lintcode.com/en/problem/longest-increasing-continuous-subsequence-ii/)
  * [Max Square](https://leetcode.com/problems/maximal-square/)
* Greedy
 * [Beat Time to Buy and Sell Stock II](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/)
* Recursion
 * [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/)
 * [Same Tree](https://leetcode.com/problems/same-tree/)
 * [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/)
 * [Top Down recursion Validate Binary Tree](https://leetcode.com/problems/validate-binary-search-tree/)
* Bit Manipulation
 * [Single Number](https://leetcode.com/problems/single-number/) Xor is associative and commutative
* Union Find
* Two Pointers(linked list trick)
  * [Remove Nth from the end of list](https://leetcode.com/problems/remove-nth-node-from-end-of-list/)
* Math
 * [Excel Sheet Column Number](https://leetcode.com/problems/excel-sheet-column-number/)
 * [Factorial Trailing Zeroes](https://leetcode.com/problems/factorial-trailing-zeroes/)
* String