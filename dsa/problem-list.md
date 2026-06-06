# DSA — 50 problems over 12 weeks

The full list. Each sprint's milestone file has the same problems linked in context — this file is the single source of truth if you want to see everything at once.

**Approach:** 30 minutes per problem. Stuck after 30? Watch the [NeetCode](https://www.youtube.com/@NeetCodeIO) video, then **re-implement from memory**. The act of typing the solution from your head — not copying — is what builds the pattern recognition.

**Cadence:** ~4 problems per week. Solve daily, even one easy. Consistency beats intensity.

**Where solutions go:** A separate repo called `dsa-solutions`, organized by pattern:

```
dsa-solutions/
├── arrays-hashing/
│   ├── 1-two-sum.md
│   ├── 1-two-sum.java
│   └── ...
├── two-pointers/
├── sliding-window/
├── stack-queue/
├── linked-list/
├── trees/
├── heap/
├── binary-search/
├── graphs/
└── dp/
```

For each problem, include a **`<problem>.md`** with: the problem in your own words, the approach, and the time/space complexity. The `.java` file is the solution.

---

## Sprint 1 (Weeks 1–2) — Arrays & strings

Pattern: **build pattern-recognition for the simplest problems before adding complexity.**

| # | Problem | Difficulty | Pattern |
|---|---|---|---|
| 1 | [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) | Easy | Hashing |
| 2 | [Valid Anagram](https://leetcode.com/problems/valid-anagram/) | Easy | Hashing / counting |
| 3 | [Two Sum](https://leetcode.com/problems/two-sum/) | Easy | Hashing |
| 4 | [Group Anagrams](https://leetcode.com/problems/group-anagrams/) | Medium | Hashing |
| 5 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | Medium | Bucket sort |
| 6 | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) | Medium | Prefix / suffix |
| 7 | [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) | Easy | Two pointers |
| 8 | [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | Easy | Sliding window |

## Sprint 2 (Weeks 3–4) — Two pointers, sliding window, hashing

| # | Problem | Difficulty | Pattern |
|---|---|---|---|
| 9 | [Two Sum II — Input Array Is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) | Medium | Two pointers |
| 10 | [3Sum](https://leetcode.com/problems/3sum/) | Medium | Sorting + two pointers |
| 11 | [Container With Most Water](https://leetcode.com/problems/container-with-most-water/) | Medium | Two pointers |
| 12 | [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | Medium | Sliding window |
| 13 | [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/) | Medium | Sliding window |
| 14 | [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) | Medium | Hashing |
| 15 | [Valid Sudoku](https://leetcode.com/problems/valid-sudoku/) | Medium | Hashing |
| 16 | [Permutation in String](https://leetcode.com/problems/permutation-in-string/) | Medium | Sliding window |

## Sprint 3 (Weeks 5–6) — Stacks, queues, linked lists

| # | Problem | Difficulty | Pattern |
|---|---|---|---|
| 17 | [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) | Easy | Stack |
| 18 | [Min Stack](https://leetcode.com/problems/min-stack/) | Medium | Stack |
| 19 | [Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) | Medium | Stack |
| 20 | [Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) | Medium | Backtracking |
| 21 | [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | Medium | Monotonic stack |
| 22 | [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) | Easy | Pointers |
| 23 | [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) | Easy | Pointers |
| 24 | [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) | Easy | Floyd's |

## Sprint 4 (Weeks 7–8) — Trees & recursion

| # | Problem | Difficulty | Pattern |
|---|---|---|---|
| 25 | [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) | Easy | Recursion |
| 26 | [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | Easy | Recursion / BFS |
| 27 | [Same Tree](https://leetcode.com/problems/same-tree/) | Easy | Recursion |
| 28 | [Balanced Binary Tree](https://leetcode.com/problems/balanced-binary-tree/) | Easy | Recursion |
| 29 | [Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/) | Easy | Recursion |
| 30 | [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) | Medium | BFS |
| 31 | [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) | Medium | Recursion / bounds |
| 32 | [Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view/) | Medium | BFS |

## Sprint 5 (Weeks 9–10) — Heap, binary search, sorting

| # | Problem | Difficulty | Pattern |
|---|---|---|---|
| 33 | [Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/) | Easy | Min-heap |
| 34 | [Last Stone Weight](https://leetcode.com/problems/last-stone-weight/) | Easy | Max-heap |
| 35 | [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/) | Medium | Heap |
| 36 | [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) | Medium | Heap / quickselect |
| 37 | [Binary Search](https://leetcode.com/problems/binary-search/) | Easy | Binary search |
| 38 | [Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/) | Medium | Binary search |
| 39 | [Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/) | Medium | Binary search on answer |
| 40 | [Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | Medium | Binary search |
| 41 | [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | Medium | Binary search |
| 42 | [Task Scheduler](https://leetcode.com/problems/task-scheduler/) | Medium | Heap |

## Sprint 6 (Weeks 11–12) — Graphs & DP basics

| # | Problem | Difficulty | Pattern |
|---|---|---|---|
| 43 | [Number of Islands](https://leetcode.com/problems/number-of-islands/) | Medium | DFS / BFS |
| 44 | [Clone Graph](https://leetcode.com/problems/clone-graph/) | Medium | DFS / BFS |
| 45 | [Max Area of Island](https://leetcode.com/problems/max-area-of-island/) | Medium | DFS |
| 46 | [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) | Medium | BFS |
| 47 | [Course Schedule](https://leetcode.com/problems/course-schedule/) | Medium | Topological sort |
| 48 | [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) | Easy | DP — intro |
| 49 | [House Robber](https://leetcode.com/problems/house-robber/) | Medium | DP |
| 50 | [Coin Change](https://leetcode.com/problems/coin-change/) | Medium | DP |

---

## After the program

If you finish early or want to keep going, follow the **[NeetCode 150](https://neetcode.io/practice)** list and tackle problems by pattern. The 50 above are the foundation; the next 100 are the depth.

Make problem-solving a permanent daily habit. Not a phase.
