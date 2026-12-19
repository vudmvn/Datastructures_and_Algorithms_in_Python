# 📝 Practice Problems, Conceptual Quizzes & Coding Exercises: Trees, Binary Search Trees & Self-Balancing AVL Trees

**Last updated:** December 19, 2026

> **Course:** Data Structures and Algorithms in Python (DSAI1002)  
> **Lecturer:** Dr. Minh Duc Vu (`minhvd@neu.edu.vn`)  
> **Institution:** Faculty of Data Science and Artificial Intelligence – National Economics University (NEU)  
> **Topic:** Binary Trees, Binary Search Trees (BST), and Self-Balancing AVL Trees  
> **References:** Narasimha Karumanchi (2020), *Data Structures and Algorithmic Thinking with Python*, Chapter 6; Michael T. Goodrich, Roberto Tamassia, & Michael H. Goldwasser (2013), *Data Structures and Algorithms in Python*, Chapters 8 & 11.  
> **Structure of this Document:**
> - **Part 1:** Conceptual Multiple-Choice Quizzes (12 questions `Quiz 01`–`Quiz 12` with detailed answers and explanations)
> - **Part 2:** Theoretical & Analytical Problems (5 in-depth structural trace, proof, and memory analysis problems `T1`–`T5`)
> - **Part 3:** Core ADT Implementation & Operations – Tree Traversals, BST & Self-Balancing AVL Trees (3 comprehensive suites `C01`–`C03`)
> - **Part 4:** Coding Practice – Easy Level (6 curated LeetCode & GeeksforGeeks problems `01`–`06` with complete Python solutions)
> - **Part 5:** Coding Practice – Medium Level (6 curated LeetCode & GeeksforGeeks problems `07`–`12` with complete Python solutions)

---

## 📌 Coding Problem Set Index (LeetCode & GeeksforGeeks)

### Group I: Core Data Structures & Operations (Traversals / BST / AVL)

| No. | Problem Name | Structure | Core Operations | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| C01 | **Binary Tree Traversals Suite** | Binary Tree | Recursive & Iterative `Pre-order`, `In-order`, `Post-order` + `Level-order` BFS | [#144](https://leetcode.com/problems/binary-tree-preorder-traversal/) \| [#94](https://leetcode.com/problems/binary-tree-inorder-traversal/) \| [#145](https://leetcode.com/problems/binary-tree-postorder-traversal/) \| [#102](https://leetcode.com/problems/binary-tree-level-order-traversal/) | [GfG Preorder](https://www.geeksforgeeks.org/problems/preorder-traversal/1) \| [GfG Inorder](https://www.geeksforgeeks.org/problems/inorder-traversal/1) \| [GfG Postorder](https://www.geeksforgeeks.org/problems/postorder-traversal/1) \| [GfG Level Order](https://www.geeksforgeeks.org/problems/level-order-traversal/1) |
| C02 | **Binary Search Tree Core Operations** | BST | `searchBST`, `insertIntoBST`, `deleteNode` (all 3 deletion cases) | [#700](https://leetcode.com/problems/search-in-a-binary-search-tree/) \| [#701](https://leetcode.com/problems/insert-into-a-binary-search-tree/) \| [#450](https://leetcode.com/problems/delete-node-in-a-bst/) | [GfG Search](https://www.geeksforgeeks.org/problems/search-a-node-in-bst/1) \| [GfG Insert](https://www.geeksforgeeks.org/problems/insert-a-node-in-a-bst/1) \| [GfG Delete](https://www.geeksforgeeks.org/problems/delete-a-node-from-bst/1) |
| C03 | **Self-Balancing AVL Tree Core** | AVL Tree | `insert`, `delete`, `LL`/`RR`/`LR`/`RL` rotations, pruned `range_query` | — | [GfG AVL Insert](https://www.geeksforgeeks.org/problems/avl-tree-insertion/1) \| [GfG AVL Delete](https://www.geeksforgeeks.org/problems/avl-tree-deletion/1) \| [GfG BST Range](https://www.geeksforgeeks.org/problems/print-bst-elements-in-given-range/1) |

### Group II: Hands-on Coding Practice – Easy Level

| No. | Problem Name | Difficulty | Core Technique | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| 01 | **Maximum Depth of Binary Tree** | 🟢 Easy | Bottom-up Divide-and-Conquer DFS / Level-by-Level BFS | [#104](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | [GfG Practice](https://www.geeksforgeeks.org/problems/height-of-binary-tree/1) |
| 02 | **Invert Binary Tree** | 🟢 Easy | Recursive & Iterative Subtree Swap (`left` $\leftrightarrow$ `right`) | [#226](https://leetcode.com/problems/invert-binary-tree/) | [GfG Practice](https://www.geeksforgeeks.org/problems/mirror-tree/1) |
| 03 | **Symmetric Tree** | 🟢 Easy | Dual-Subtree Mirror Recursion | [#101](https://leetcode.com/problems/symmetric-tree/) | [GfG Practice](https://www.geeksforgeeks.org/problems/symmetric-tree/1) |
| 04 | **Balanced Binary Tree** | 🟢 Easy | $O(n)$ Bottom-up Height Check with `-1` Early-Exit Sentinel | [#110](https://leetcode.com/problems/balanced-binary-tree/) | [GfG Practice](https://www.geeksforgeeks.org/problems/check-for-balanced-tree/1) |
| 05 | **Diameter of Binary Tree** | 🟢 Easy | Post-order Depth Aggregation (`left_depth + right_depth`) | [#543](https://leetcode.com/problems/diameter-of-binary-tree/) | [GfG Practice](https://www.geeksforgeeks.org/problems/diameter-of-binary-tree/1) |
| 06 | **Range Sum of BST** | 🟢 Easy | BST Ordering Invariant Branch Pruning | [#938](https://leetcode.com/problems/range-sum-of-bst/) | [GfG Practice](https://www.geeksforgeeks.org/problems/range-sum-of-bst/1) |

### Group III: Hands-on Coding Practice – Medium Level

| No. | Problem Name | Difficulty | Core Technique | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| 07 | **Validate Binary Search Tree** | 🟡 Medium | Strict Open-Interval `(low, high)` Bound Propagation | [#98](https://leetcode.com/problems/validate-binary-search-tree/) | [GfG Practice](https://www.geeksforgeeks.org/problems/check-for-bst/1) |
| 08 | **Kth Smallest Element in a BST** | 🟡 Medium | Iterative Explicit-Stack In-order Traversal with Early Stopping | [#230](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) | [GfG Practice](https://www.geeksforgeeks.org/problems/find-k-th-smallest-element-in-bst/1) |
| 09 | **Lowest Common Ancestor of BT & BST** | 🟡 Medium | $O(h)$ BST Split-Point Search & $O(n)$ Post-order General Tree DFS | [#235](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) \| [#236](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | [GfG LCA BST](https://www.geeksforgeeks.org/problems/lowest-common-ancestor-in-a-bst/1) \| [GfG LCA BT](https://www.geeksforgeeks.org/problems/lowest-common-ancestor-in-a-binary-tree/1) |
| 10 | **Construct Binary Tree from Preorder & Inorder** | 🟡 Medium | $O(n)$ Hash Map In-order Index Lookup + Pre-order Pointer | [#105](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) | [GfG Practice](https://www.geeksforgeeks.org/problems/construct-tree-1/1) |
| 11 | **Binary Tree Right Side View & Zigzag Level Order** | 🟡 Medium | Level-order BFS Boundary Capture & Double-Ended `deque` | [#199](https://leetcode.com/problems/binary-tree-right-side-view/) \| [#103](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/) | [GfG Right View](https://www.geeksforgeeks.org/problems/right-view-of-binary-tree/1) \| [GfG ZigZag](https://www.geeksforgeeks.org/problems/zigzag-tree-traversal/1) |
| 12 | **Balance a Binary Search Tree** | 🟡 Medium | Iterative In-order Flattening + Midpoint Divide-and-Conquer | [#1382](https://leetcode.com/problems/balance-a-binary-search-tree/) | [GfG Practice](https://www.geeksforgeeks.org/problems/normal-bst-to-balanced-bst/1) |

---

# Part 1: Conceptual Multiple-Choice Quizzes

### Quiz 01. Tight Height Bounds of a Binary Tree
Under the standard **edge-based** definition of tree height (where a single-node tree has height $h = 0$ and an empty tree has height $h = -1$), what are the minimum possible height $h_{\min}$ and maximum possible height $h_{\max}$ of a binary tree containing $n = 100$ nodes?

- [ ] A. $h_{\min} = 7$ and $h_{\max} = 100$
- [ ] B. $h_{\min} = 6$ and $h_{\max} = 99$
- [ ] C. $h_{\min} = 5$ and $h_{\max} = 99$
- [ ] D. $h_{\min} = 6$ and $h_{\max} = 50$

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- A binary tree of height $h$ contains at least $n_{\min} = h + 1$ nodes (achieved by a degenerate single-branch chain) and at most $n_{\max} = 2^{h+1} - 1$ nodes (achieved by a perfect binary tree).
- Inverting $h + 1 \le n \le 2^{h+1} - 1$ yields the tight bounds on height $h$:
  $$\lfloor \log_2 n \rfloor \le h \le n - 1$$
- Substituting $n = 100$: since $2^6 = 64 \le 100 < 128 = 2^7$, we obtain $h_{\min} = \lfloor \log_2 100 \rfloor = 6$ (realized by a complete binary tree) and $h_{\max} = 100 - 1 = 99$ (realized by a skewed chain).

</details>

---

### Quiz 02. Binary Tree Structural Archetypes: Full vs. Complete vs. Perfect
Which of the following statements is **most accurate** regarding binary tree structural classifications and array memory representations?

- [ ] A. Every Full (Proper) Binary Tree is necessarily a Complete Binary Tree.
- [ ] B. Every Complete Binary Tree is necessarily a Full (Proper) Binary Tree.
- [ ] C. A Complete Binary Tree fills every level completely except possibly the deepest level, where all nodes are packed as far left as possible; consequently, it maps into a contiguous 0-indexed array of length $n$ with zero wasted slots (`left = 2*i + 1`, `right = 2*i + 2`).
- [ ] D. A Perfect Binary Tree can contain any positive even number of nodes.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: C**

**Explanation:**
- **Full (Proper) Binary Tree:** Every node has strictly $0$ or $2$ children. A full tree can grow arbitrarily deep on its right branch while its root's left child is a leaf at depth $1$, so it need **not** be complete (eliminating A).
- **Complete Binary Tree:** Whenever the total node count $n$ is even (e.g., $n = 2$: a root and its left child), the last internal node has degree $1$, so it is **not** full (eliminating B).
- **Perfect Binary Tree:** All internal nodes have $2$ children and all leaves share depth $h$, implying $n = 2^{h+1} - 1$, which is strictly **odd** for all $h \ge 0$ (eliminating D).
- Because a **Complete Binary Tree** has no structural gaps in level-order sequence, it achieves a compact implicit array layout without pointers (the foundational layout of a **Binary Heap**).

</details>

---

### Quiz 03. Leaf-to-Internal-Node Theorem on Full Binary Trees ($L = I + 1$)
Suppose a non-empty Full (Proper) Binary Tree—in which every internal node has strictly two children—contains exactly $I = 47$ internal nodes. How many leaf nodes $L$ and how many total nodes $n$ does the tree contain?

- [ ] A. $L = 47, \quad n = 94$
- [ ] B. $L = 48, \quad n = 95$
- [ ] C. $L = 46, \quad n = 93$
- [ ] D. Cannot be uniquely determined without knowing whether the tree is balanced or skewed.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
In *every* non-empty Full Binary Tree—regardless of whether its topology is balanced or skewed—the identity **$L = I + 1$** holds unconditionally!
- **Edge-counting proof:** Total nodes satisfy $n = I + L$, so the tree has $|E| = n - 1 = I + L - 1$ edges. Simultaneously, outgoing downward edges originate exclusively from internal nodes, each contributing exactly $2$ edges, so $|E| = 2I$.
- Equating the two expressions gives $2I = I + L - 1 \implies L = I + 1$.
- For $I = 47$, we obtain $L = 47 + 1 = 48$ leaves and $n = I + L = 47 + 48 = 95$ total nodes.

</details>

---

### Quiz 04. Properties of Pre-order, In-order, Post-order & Level-order Traversals
Consider a Perfect Binary Tree with $n = 2^{h+1} - 1$ nodes. Which of the following statements regarding tree traversal algorithms is **false**?

- [ ] A. In a **Pre-order** sequence, the first element is always the tree's root; in a **Post-order** sequence, the last element is always the tree's root.
- [ ] B. An **In-order** traversal of a valid Binary Search Tree (BST) with distinct keys always visits keys in strictly ascending order.
- [ ] C. On a perfect binary tree of $n$ nodes, both Depth-First Search (`stack`) and Level-Order Breadth-First Search (`deque`) require $O(\log n)$ peak auxiliary memory.
- [ ] D. All four traversals (Pre-order, In-order, Post-order, Level-order) visit every node exactly once and run in $\Theta(n)$ time.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: C (False Statement)**

**Explanation:**
- On a perfect binary tree of $n$ nodes, the height is $h = \Theta(\log n)$, so a DFS call stack or explicit stack stores at most one root-to-leaf path of length $O(h) = O(\log n)$.
- By contrast, the **Level-order BFS** queue (`collections.deque`) at the deepest level simultaneously holds all $w = \frac{n + 1}{2}$ leaf nodes! Hence, peak auxiliary space for BFS on a perfect binary tree is **$O(w) = \Theta(n)$**, not $O(\log n)$.

</details>

---

### Quiz 05. Unique Binary Tree Reconstruction from Traversal Sequences
Assume a binary tree stores pairwise distinct keys. Which of the following inputs is **insufficient** to uniquely reconstruct the exact structure of an arbitrary binary tree?

- [ ] A. Its **Pre-order** traversal sequence combined with its **In-order** traversal sequence.
- [ ] B. Its **Post-order** traversal sequence combined with its **In-order** traversal sequence.
- [ ] C. Its **Pre-order** traversal sequence combined with its **Post-order** traversal sequence (with no additional structural constraints).
- [ ] D. Its **Pre-order** traversal sequence alone, together with the guarantee that the tree is a **Binary Search Tree (BST)**.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: C**

**Explanation:**
- Without an **In-order** sequence to separate left descendants from right descendants, **Pre-order + Post-order** cannot distinguish whether a single child of a degree-1 node is a *left* child or a *right* child. Minimal 2-node counterexample:
  - Tree 1: root `A` with **left** child `B` $\implies \text{Pre} = [A, B], \text{Post} = [B, A]$.
  - Tree 2: root `A` with **right** child `B` $\implies \text{Pre} = [A, B], \text{Post} = [B, A]$.  
  Two structurally distinct binary trees produce identical Pre-order and Post-order sequences!
- *(Note:* If the tree is additionally guaranteed to be a **Full / Proper Binary Tree**—so degree-1 nodes cannot exist—then Pre-order + Post-order *does* uniquely determine the tree. Under option D, sorting the Pre-order keys immediately recovers the exact In-order sequence of the BST, reducing to Pre-order + In-order!).

</details>

---

### Quiz 06. The Local-Check Pitfall vs. Global BST Ordering Invariant
A student attempts to validate a Binary Search Tree by checking at every node `u` solely whether `u.left.val < u.val` (if `u.left` exists) and `u.right.val > u.val` (if `u.right` exists). For which of the following trees does this flawed function return `True` even though the tree **violates** the BST invariant?

- [ ] A. Root `20`; left child `10` (with left child `5`, right child `15`); right child `30`.
- [ ] B. Root `20`; left child `10` (with left child `5`, right child `25`); right child `30`.
- [ ] C. Root `20`; left child `25`; right child `30`.
- [ ] D. Root `20`; left child `None`; right child `30` (with right child `40`).

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
In Option B:
- At root `20`: left child `10 < 20` and right child `30 > 20` (locally valid).
- At node `10`: left child `5 < 10` and right child `25 > 10` (also locally valid!).
- However, node `25` resides inside the **left subtree of root `20`** while carrying a key $25 > 20$, violating the **global BST ordering invariant** (*every* descendant in `u.left` must be strictly less than `u.val`). Correct validation requires propagating strict open interval bounds `(low, high)` down the recursion (constraining `10.right` to `(10, 20)`).

</details>

---

### Quiz 07. Mechanics of Deleting a Node with Two Children in a BST
When deleting a node $u$ that possesses **two non-empty children** in a BST, the standard algorithm copies the key of $u$'s **In-order Successor** $s = \min(u.\text{right})$ into $u$, and subsequently deletes node $s$ from $u.\text{right}$. Why is deleting $s$ guaranteed to be structurally simple and never recursively trigger another two-child deletion?

- [ ] A. Because $s$ is always a leaf node with zero children.
- [ ] B. Because $s$ is the minimum-key node in $u.\text{right}$, it is **guaranteed to have no left child** (`s.left is None`); hence $s$ has at most one right child and reduces immediately to Case 1 (leaf) or Case 2 (single child).
- [ ] C. Because $s$ is always the immediate right child of $u$.
- [ ] D. Because $u.\text{right}$ automatically rebalances itself during `find_min`.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- Suppose for contradiction that $s = \min(u.\text{right})$ had a non-null left child $c = s.\text{left}$. By the BST ordering invariant, $c.\text{val} < s.\text{val}$ while $c$ still belongs to $u.\text{right}$—contradicting the minimality of $s$!
- Note that $s$ **may still possess a right child** (`s.right is not None`), so Option A is false. Because `s.left is None`, removing $s$ simply splices `s`'s parent directly to `s.right`. Symmetrically, if we chose the **In-order Predecessor** $p = \max(u.\text{left})$, then `p.right` would be guaranteed `None`.

</details>

---

### Quiz 08. Worst-Case BST Construction Cost on Pre-Sorted Input
If a sequence of $n$ strictly increasing integers `[1, 2, 3, ..., n]` is inserted one by one into an initially empty, **unbalanced** Binary Search Tree, what is the asymptotic total time required to complete all $n$ insertions?

- [ ] A. $\Theta(n)$
- [ ] B. $\Theta(n \log n)$
- [ ] C. $\Theta(n^2)$
- [ ] D. $\Theta(\log n)$

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: C**

**Explanation:**
- Inserting strictly ascending keys into an unbalanced BST appends every incoming key as the rightmost leaf, degenerating the tree into a right-skewed chain whose height grows as $0, 1, 2, \dots, n - 1$.
- The $i$-th insertion traverses $i - 1$ nodes from the root, yielding a total runtime of:
  $$\sum_{i=1}^{n} (i - 1) = \frac{n(n - 1)}{2} = \Theta(n^2)$$
- By contrast, inserting the exact same sorted sequence into a self-balancing **AVL Tree** triggers periodic $O(1)$ rotations that maintain $h = O(\log n)$ throughout, bounding total construction time to worst-case **$\Theta(n \log n)$**.

</details>

---

### Quiz 09. AVL Balance Factors and Double Rotations
During an insertion into an AVL tree, suppose the lowest unbalanced ancestor is node $z$ with Balance Factor $BF(z) = \text{height}(z.\text{left}) - \text{height}(z.\text{right}) = +2$, and its left child $y = z.\text{left}$ has Balance Factor $BF(y) = -1$. Which rebalancing operation is **required** to restore the AVL height invariant?

- [ ] A. A single Right Rotation at $z$ (`rotate_right(z)`).
- [ ] B. A single Left Rotation at $z$ (`rotate_left(z)`).
- [ ] C. A **Left-Right (LR)** double rotation: first Left-Rotate $y$ (`z.left = rotate_left(y)`), then Right-Rotate $z$ (`rotate_right(z)`).
- [ ] D. A **Right-Left (RL)** double rotation: first Right-Rotate $y$, then Left-Rotate $z$.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: C**

**Explanation:**
- $BF(z) = +2$ indicates that $z$ is **Left-heavy**.
- $BF(y) = -1$ indicates that within $y$'s subtree, the extra height leans to the **Right** (forming an inner zig-zag path $z \xrightarrow{\text{Left}} y \xrightarrow{\text{Right}} x$).
- Applying a single Right Rotation directly to $z$ (Option A) fails because the tall inner subtree $x$ merely transfers from `y.right` to `z.left` at the exact same depth, leaving the new root unbalanced at $BF = -2$!
- We must first straighten the zig-zag via a **Left Rotation at $y$** (reducing the configuration to Left-Left), followed by a **Right Rotation at $z$** (promoting $x$ above both $y$ and $z$).

</details>

---

### Quiz 10. Minimum Nodes in an AVL Tree & Fibonacci Recurrence
Let $N(h)$ denote the **minimum** number of nodes required to construct a valid AVL tree of edge-based height $h$ (with base cases $N(0) = 1$ and $N(1) = 2$). What is the exact value of $N(5)$—the minimum number of nodes in an AVL tree of height $h = 5$?

- [ ] A. $12$ nodes
- [ ] B. $15$ nodes
- [ ] C. $20$ nodes
- [ ] D. $32$ nodes

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: C**

**Explanation:**
To attain height $h$ using as few nodes as possible while keeping $|BF(\text{root})| \le 1$, one subtree of the root must have height $h - 1$ with $N(h - 1)$ nodes, and the sibling subtree must take the smallest permitted height $h - 2$ with $N(h - 2)$ nodes:
$$N(h) = 1 + N(h - 1) + N(h - 2)$$
Evaluating iteratively from the base cases:
- $N(0) = 1$
- $N(1) = 2$
- $N(2) = 1 + 2 + 1 = 4$
- $N(3) = 1 + 4 + 2 = 7$
- $N(4) = 1 + 7 + 4 = 12$
- $N(5) = 1 + 12 + 7 = \mathbf{20}$  
*(Cross-check via the closed-form identity $N(h) = F_{h+3} - 1$: since $F_8 = 21$, $N(5) = 21 - 1 = 20$ nodes).*

</details>

---

### Quiz 11. Worst-Case Rotation Counts: AVL Insertion vs. AVL Deletion
Comparing the worst-case number of rebalancing rotations performed during a single `insert(key)` versus a single `delete(key)` on an $n$-node AVL tree, which statement is **true**?

- [ ] A. Both `insert` and `delete` require at most $1$ rotation (single or double).
- [ ] B. Both `insert` and `delete` may trigger $\Theta(\log n)$ rotations along the path to the root.
- [ ] C. `insert` requires **at most $1$ rotation** (single or double) globally across the entire tree, whereas `delete` may trigger up to **$O(\log n)$ cascading rotations** along the backtracking path to the root.
- [ ] D. `delete` never requires rotations because removing a node can only shrink the tree.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: C**

**Explanation:**
- **During `insert`:** Prior to insertion, the lowest unbalanced ancestor $z$ had subtree height $H$. The insertion increased $z$'s height to $H + 1$ (creating $|BF(z)| = 2$). Executing a single or double rotation at $z$ restores that subtree's height back to **exactly $H$**. Because every ancestor above $z$ observes zero change in subtree height, no further imbalances can occur above $z$ $\implies$ at most $1$ rotation!
- **During `delete`:** Rebalancing at $z$ can reduce the rebalanced subtree's height from $H$ to **$H - 1$**. That height decrease may shift the balance factor of $z$'s parent from $\pm 1$ to $\pm 2$, cascading up to $O(h) = O(\log n)$ rotations all the way to the root.

</details>

---

### Quiz 12. Ordered Range Query Complexity $O(\log n + k)$ on an AVL Tree
Given an AVL tree storing $n$ distinct keys, we execute `range_search(low, high)` using **BST subtree pruning** to report all $k$ keys satisfying $\text{low} \le \text{key} \le \text{high}$ in sorted order. What is the worst-case time complexity of this query?

- [ ] A. $O(n)$ regardless of $k$.
- [ ] B. $O(\log n + k)$
- [ ] C. $O(k \log n)$
- [ ] D. $O(1 + k)$, identical to a hash table (`dict`).

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- At any visited node `u`: if `u.key <= low`, the entire left subtree `u.left` contains keys strictly less than `low` and is pruned without inspection; symmetrically, if `u.key >= high`, `u.right` is pruned completely.
- Every node visited by the recursive query belongs to one of three sets:
  1. Nodes on the root-to-leaf search boundary for `low`: at most $h + 1 = O(\log n)$ nodes.
  2. Nodes on the root-to-leaf search boundary for `high`: at most $h + 1 = O(\log n)$ nodes.
  3. Nodes lying strictly inside `[low, high]` and their internal subtrees between the boundaries: bounded linearly by $O(k)$.
- Thus, total work is strictly **$O(\log n + k)$** in the worst case. (Note regarding Option D: hash tables scramble key order via hashing, forcing a full $\Theta(n)$ table scan for any range predicate!).

</details>

---

---

# Part 2: Theoretical & Analytical Problems

## Problem T1. Step-by-Step Unique Binary Tree Reconstruction from Pre-order and In-order Sequences

### Problem Statement
A binary tree of $9$ nodes labeled with pairwise distinct uppercase letters produces the following traversal sequences:
- **Pre-order ($NLR$):** `[F, B, A, D, C, E, G, I, H]`
- **In-order ($LNR$):**  `[A, B, C, D, E, F, G, H, I]`

1. State the divide-and-conquer invariant explaining why **Pre-order + In-order** always determines a **unique** binary tree.
2. Execute a complete step-by-step recursive trace partitioning the root, left subarray, and right subarray at each level, and draw the resulting ASCII binary tree.
3. From your reconstructed tree, write down its **Post-order ($LRN$)** and **Level-order (BFS)** traversal sequences.
4. Mathematically contrast the time complexity of a naive implementation using `inorder.index(root_val)` with list slicing against an optimal Hash Map + index-boundary implementation.

<details>
<summary><strong>Detailed Solution</strong></summary>

### 1. Divide-and-Conquer Uniqueness Invariant
- Under **Pre-order** ($\text{Root} \to \text{Left} \to \text{Right}$), the very first element of any non-empty subtree's Pre-order segment is **unambiguously its root** $r$.
- Because all keys are distinct, $r$ occurs at a **unique** index `mid` inside the corresponding **In-order** segment ($\text{Left} \to \text{Root} \to \text{Right}$).
- Index `mid` partitions the In-order segment into two disjoint sets: all $k$ elements to the left of `mid` form the left subtree $T_L$, and all elements to the right of `mid` form the right subtree $T_R$. Simultaneously, the next $k$ elements immediately following $r$ in Pre-order form the Pre-order sequence of $T_L$, and the remainder forms the Pre-order sequence of $T_R$. By structural induction on subtree size, every root and left/right child assignment is uniquely determined!

### 2. Step-by-Step Partition Trace & ASCII Diagram
- **Step 1 (Global Root):** First element of Pre-order is **`F`**. Locate `F` in In-order `[A, B, C, D, E | F | G, H, I]`:
  - Left subtree of `F`: In-order `[A, B, C, D, E]` ($5$ nodes), matching Pre-order `[B, A, D, C, E]`.
  - Right subtree of `F`: In-order `[G, H, I]` ($3$ nodes), matching Pre-order `[G, I, H]`.
- **Step 2 (Left Subtree of `F`):** First element of `[B, A, D, C, E]` is **`B`**. Split In-order `[A | B | C, D, E]`:
  - Left child of `B`: `[A]` ($1$ node $\implies$ leaf **`A`**).
  - Right subtree of `B`: In-order `[C, D, E]`, Pre-order `[D, C, E]`.
- **Step 3 (Right Subtree of `B`):** First element of `[D, C, E]` is **`D`**. Split In-order `[C | D | E]`:
  - Left child of `D`: leaf **`C`**; Right child of `D`: leaf **`E`**.
- **Step 4 (Right Subtree of `F`):** First element of `[G, I, H]` is **`G`**. Split In-order `[ | G | H, I]`:
  - Left child of `G`: **`None`** (zero elements precede `G` in `[G, H, I]`).
  - Right subtree of `G`: In-order `[H, I]`, Pre-order `[I, H]`.
- **Step 5 (Right Subtree of `G`):** First element of `[I, H]` is **`I`**. Split In-order `[H | I | ]`:
  - Left child of `I`: leaf **`H`**; Right child of `I`: **`None`**.

**Reconstructed Binary Tree:**
```text
              [ F ]
             /     \
          [ B ]   [ G ]
          /   \       \
       [ A ] [ D ]   [ I ]
             /   \    /
          [ C ] [ E ][ H ]
```

### 3. Derived Post-order and Level-order Sequences
- **Post-order ($LRN$):** `['A', 'C', 'E', 'D', 'B', 'H', 'I', 'G', 'F']`
- **Level-order (BFS):** `['F', 'B', 'G', 'A', 'D', 'I', 'C', 'E', 'H']`

### 4. Complexity Contrast: Naive $O(n^2)$ vs. Hash Map $O(n)$
- **Naive `.index()` + Slicing:** Scanning for `root_val` via `inorder.index(root_val)` and copying sublists takes $\Theta(m)$ time on a segment of length $m$. On a left-skewed chain of $n$ nodes, the recurrence degrades to $T(n) = T(n - 1) + \Theta(n) \implies \mathbf{T(n) = \Theta(n^2)}$.
- **Hash Map + Index Boundaries:** Precomputing `inorder_map = {val: i for i, val in enumerate(inorder)}` takes $\Theta(n)$ preprocessing time and space. Passing integer boundary indices `(in_left, in_right)` resolves `mid = inorder_map[root_val]` in $O(1)$ time with zero array copying, achieving $T(n) = T(k) + T(n - 1 - k) + O(1) \implies \mathbf{T(n) = \Theta(n)}$ across *all* tree topologies.

</details>

---

## Problem T2. Tracing BST Insertions and Three-Case Deletions with ASCII Diagrams

### Problem Statement
Consider an initially empty Binary Search Tree (BST).
1. Insert the following sequence of $9$ keys in the exact order given: `[50, 30, 70, 20, 40, 60, 80, 35, 65]`. Draw the resulting ASCII BST and report its edge-based height $h$.
2. Starting from the tree built in Step 1, execute the following **three sequential deletions** cumulatively (using the **In-order Successor** replacement convention for two-child deletions). Draw the updated ASCII tree after **each** deletion and explicitly identify which deletion case applies:
   - Operation (a): `delete(20)`
   - Operation (b): `delete(40)`
   - Operation (c): `delete(50)`

<details>
<summary><strong>Detailed Solution</strong></summary>

### 1. BST After Inserting `[50, 30, 70, 20, 40, 60, 80, 35, 65]`
- `50` becomes the root; `30 < 50` attaches left, `70 > 50` attaches right.
- `20` and `40` become left and right children of `30`; `35` descends `50 -> 30 -> 40` to become `40.left`.
- `60` and `80` become left and right children of `70`; `65` descends `50 -> 70 -> 60` to become `60.right`.

```text
                [ 50 ]                      (Depth 0)
               /      \
           [ 30 ]    [ 70 ]                 (Depth 1)
           /    \    /    \
        [20]   [40][60]  [80]               (Depth 2)
               /      \
            [35]      [65]                  (Depth 3)
```
Edge-based tree height: **$h = 3$**. Verification In-order sequence: `[20, 30, 35, 40, 50, 60, 65, 70, 80]`.

### 2. Cumulative Three-Case Deletion Trace

#### (a) `delete(20)` — Case 1: Deleting a Leaf Node
Node `20` has zero children (`left = None, right = None`). We simply detach it by setting parent `30.left = None`:

```text
                [ 50 ]
               /      \
           [ 30 ]    [ 70 ]
                \    /    \
               [40][60]  [80]
               /      \
            [35]      [65]
```

#### (b) `delete(40)` — Case 2: Deleting a Node with One Child
Node `40` has a single left child `35` (`40.right is None`). Parent `30` bypasses `40`, linking `30.right` directly to `35`:

```text
                [ 50 ]
               /      \
           [ 30 ]    [ 70 ]
                \    /    \
               [35][60]  [80]
                      \
                      [65]
```

#### (c) `delete(50)` — Case 3: Deleting a Node with Two Children
Root `50` has two non-empty children (`30` and `70`):
1. Locate `50`'s **In-order Successor**: step right to `70`, then slide as far left as possible $\implies$ node **`60`** (note `60.left is None`, while `60.right` is `65`).
2. Copy key `60` into the root node (replacing `50`).
3. Recursively delete `60` from `70`'s left subtree: because node `60` has no left child and a single right child `65`, this recursive deletion executes **Case 2**, linking `70.left` directly to `65`!

```text
                [ 60 ]
               /      \
           [ 30 ]    [ 70 ]
                \    /    \
               [35][65]  [80]
```
Invariant verification: In-order traversal yields `[30, 35, 60, 65, 70, 80]` (strictly ascending), and tree height shrinks to $h = 2$.

</details>

---

## Problem T3. Step-by-Step AVL Insertion Trace Triggering All Four Rotations (RR, LL, LR, RL)

### Problem Statement
Insert the following sequence of $7$ keys sequentially into an initially empty **Self-Balancing AVL Tree**:
$$\text{Insertion Sequence: } [10, \; 20, \; 30, \; 5, \; 2, \; 8, \; 25]$$

At each step:
1. Compute the Balance Factor $BF(u) = \text{height}(u.\text{left}) - \text{height}(u.\text{right})$ along the insertion path.
2. Whenever $|BF(z)| = 2$ arises, identify the lowest unbalanced ancestor $z$, classify the exact imbalance case (**LL, RR, LR, or RL**), specify the rotation(s) executed, and draw the resulting ASCII AVL tree annotated with every node's balance factor.

<details>
<summary><strong>Detailed Solution</strong></summary>

*(Convention: $\text{height}(\text{None}) = -1$, leaf $\text{height} = 0$. Notation `k(bf)` denotes key `k` with balance factor `bf`).*

### Steps 1 & 2: Insert `10`, then Insert `20`
- Insert `10`: Single root `10(0)`.
- Insert `20`: Attaches at `10.right`. $BF(20) = 0$, $BF(10) = (-1) - 0 = -1 \in \{-1, 0, +1\}$ (valid).

### Step 3: Insert `30` $\implies$ Triggers RR Imbalance (Single Left Rotation)
- Before rebalancing: `10 -> right: 20 -> right: 30`. Bottom-up balance factors: $BF(30) = 0$, $BF(20) = -1$, **$BF(10) = -2$**.
- Lowest unbalanced ancestor: $z = 10$ ($BF = -2$), taller child $y = 20$ ($BF = -1$) $\implies$ **Right-Right (RR) Imbalance**.
- Resolution: Execute **Single Left Rotation at `10`** (`rotate_left(10)`):

```text
Before Rotation:              After RotateLeft(10):
  10(-2)                            20(0)
    \                              /     \
    20(-1)      ===>            10(0)   30(0)
      \
      30(0)
```

### Steps 4 & 5: Insert `5`, then Insert `2` $\implies$ Triggers LL Imbalance (Single Right Rotation)
- Insert `5`: Attaches at `10.left`. $BF(10) = +1$, $BF(20) = +1$ (valid).
- Insert `2`: Attaches at `5.left`. Bottom-up: $BF(2) = 0$, $BF(5) = +1$, **$BF(10) = +2$**.
- Lowest unbalanced ancestor: $z = 10$ ($BF = +2$), taller child $y = 5$ ($BF = +1$) $\implies$ **Left-Left (LL) Imbalance**.
- Resolution: Execute **Single Right Rotation at `10`** (`rotate_right(10)`), reattaching `5` as `20.left`:

```text
Before Rotation:                  After RotateRight(10):
        20(+2 pending)                   20(+1)
       /      \                         /      \
    10(+2)   30(0)                   5(0)     30(0)
    /                                /   \
  5(+1)             ===>           2(0) 10(0)
  /
2(0)
```

### Step 6: Insert `8` $\implies$ Triggers LR Imbalance (Left-Right Double Rotation)
- `8` descends `20 -> 5 -> 10` and attaches at `10.left`.
- Bottom-up balance factors:
  - $BF(8) = 0 \implies h(8) = 0$.
  - $BF(10) = 0 - (-1) = +1 \implies h(10) = 1$.
  - $BF(5) = h(2) - h(10) = 0 - 1 = -1 \implies h(5) = 2$.
  - **$BF(20) = h(5) - h(30) = 2 - 0 = +2$**!
- Lowest unbalanced ancestor: $z = 20$ ($BF = +2$), left child $y = 5$ ($BF = -1$), inner grandchild $x = 10$ $\implies$ **Left-Right (LR) Imbalance**.
- Resolution (Double Rotation):
  1. **Left-Rotate $y = 5$** (`rotate_left(5)`): promotes `10` under `20`, moves `5` to `10.left`, and transfers `8` to `5.right`.
  2. **Right-Rotate $z = 20$** (`rotate_right(20)`): promotes `10` to become the new global root!

```text
Before Rotation:           After RotateLeft(5):        After RotateRight(20):
      20(+2)                     20(+2)                        10(0)
     /      \                   /      \                      /     \
   5(-1)   30(0)             10(+2)   30(0)                5(0)     20(-1)
   /   \                     /                            /   \         \
 2(0) 10(+1)     ===>      5(0)               ===>      2(0)  8(0)     30(0)
      /                   /   \
    8(0)                2(0)  8(0)
```

### Step 7: Insert `25` $\implies$ Triggers RL Imbalance (Right-Left Double Rotation)
- `25` descends `10 -> 20 -> 30` and attaches at `30.left`.
- Bottom-up balance factors:
  - $BF(25) = 0 \implies h(25) = 0$.
  - $BF(30) = 0 - (-1) = +1 \implies h(30) = 1$.
  - **$BF(20) = h(\text{None}) - h(30) = (-1) - 1 = -2$**!
- Lowest unbalanced ancestor: $z = 20$ ($BF = -2$), right child $y = 30$ ($BF = +1$), inner grandchild $x = 25$ $\implies$ **Right-Left (RL) Imbalance**.
- Resolution (Double Rotation):
  1. **Right-Rotate $y = 30$** (`rotate_right(30)`): promotes `25` under `20` with `30` as `25.right`.
  2. **Left-Rotate $z = 20$** (`rotate_left(20)`): promotes `25` to `10.right` with children `20` and `30`!

```text
Final AVL Tree after all 7 insertions (Perfect Binary Tree of height h = 2, every node has BF = 0!):

                    [ 10 (0) ]
                   /          \
             [ 5 (0) ]      [ 25 (0) ]
             /       \      /        \
          [2(0)]   [8(0)] [20(0)]  [30(0)]
```

</details>

---

## Problem T4. Formal Proof of the $O(\log n)$ AVL Height Bound via Fibonacci Recurrence

### Problem Statement
An $n$-node AVL tree enforces $|BF(u)| = |\text{height}(u.\text{left}) - \text{height}(u.\text{right})| \le 1$ at every node $u$. Let $N(h)$ denote the **minimum** number of nodes in any valid AVL tree of edge-based height $h \ge 0$.
1. Establish the base values $N(0), N(1)$ and derive the recurrence relation $N(h) = 1 + N(h - 1) + N(h - 2)$ for all $h \ge 2$.
2. Prove by strong mathematical induction that $N(h) = F_{h+3} - 1$, where $\{F_k\}$ is the standard Fibonacci sequence ($F_1 = 1, F_2 = 1, F_k = F_{k-1} + F_{k-2}$).
3. Using the golden-ratio bound $F_k > \frac{\varphi^k}{\sqrt{5}} - 1$ where $\varphi = \frac{1 + \sqrt{5}}{2} \approx 1.61803$, derive an explicit upper bound on $h$ in terms of $\log_2 n$ and compute the exact maximum height attainable by an AVL tree holding $n = 1{,}000{,}000$ keys.

<details>
<summary><strong>Detailed Solution</strong></summary>

### 1. Base Cases and Recurrence Derivation
- **Base Cases:**
  - $h = 0$: A tree of height $0$ consists of a single root leaf $\implies N(0) = 1$.
  - $h = 1$: The root must have at least one child of height $0$; minimizing nodes leaves the other child empty ($h = -1$, $|0 - (-1)| = 1 \le 1$) $\implies N(1) = 1 + 1 + 0 = 2$.
- **Recurrence ($h \ge 2$):**
  Consider an AVL tree of height $h$ with the minimum possible node count. Because $h(\text{root}) = 1 + \max(h_L, h_R) = h$, at least one child subtree must have height $h - 1$. To minimize total nodes without violating $|h_L - h_R| \le 1$, the sibling subtree must take the smallest permissible height $h - 2$. Minimizing both subtrees recursively yields:
  $$N(h) = 1 + N(h - 1) + N(h - 2) \quad (\forall h \ge 2)$$

### 2. Strong Induction Proof of $N(h) = F_{h+3} - 1$
Recall $F_1 = 1, F_2 = 1, F_3 = 2, F_4 = 3, F_5 = 5, \dots$
- **Base Verification:**
  - $h = 0$: $F_{0+3} - 1 = F_3 - 1 = 2 - 1 = 1 = N(0)$ (Holds).
  - $h = 1$: $F_{1+3} - 1 = F_4 - 1 = 3 - 1 = 2 = N(1)$ (Holds).
- **Inductive Hypothesis:** Fix $h \ge 2$ and assume $N(m) = F_{m+3} - 1$ holds for all integers $0 \le m < h$. In particular, $N(h - 1) = F_{h+2} - 1$ and $N(h - 2) = F_{h+1} - 1$.
- **Inductive Step:** Substituting into the recurrence gives:
  $$N(h) = 1 + (F_{h+2} - 1) + (F_{h+1} - 1) = (F_{h+2} + F_{h+1}) - 1 = F_{h+3} - 1$$
  By strong mathematical induction, $N(h) = F_{h+3} - 1$ holds for all $h \ge 0$. $\blacksquare$

### 3. Explicit Logarithmic Upper Bound and Evaluation at $n = 1{,}000{,}000$
Any valid $n$-node AVL tree of height $h$ must contain at least $N(h)$ nodes:
$$n \ge N(h) = F_{h+3} - 1 > \left(\frac{\varphi^{h+3}}{\sqrt{5}} - 1\right) - 1 \implies \varphi^{h+3} < \sqrt{5}(n + 2)$$
Taking $\log_2$ on both sides:
$$(h + 3)\log_2 \varphi < \frac{1}{2}\log_2 5 + \log_2(n + 2)$$
$$h < \frac{1}{\log_2 \varphi}\log_2(n + 2) + \frac{\frac{1}{2}\log_2 5}{\log_2 \varphi} - 3$$
Since $\log_2 \varphi = \log_2(1.6180339887) \approx 0.69424$, we have $\frac{1}{\log_2 \varphi} \approx 1.44042$ and additive constant $\approx 1.6723 - 3 = -1.3277$:
$$h < 1.4405 \log_2(n + 2) - 1.327 \implies \mathbf{h = O(\log n)}$$

**Evaluation for $n = 1{,}000{,}000$:**
$$\log_2(1{,}000{,}002) \approx 19.93157 \implies h < 1.44042 \times 19.93157 - 1.3277 \approx 27.382$$
Since $h$ is an integer (indeed, $N(27) = F_{30} - 1 = 832{,}039 \le 10^6 < N(28) = F_{31} - 1 = 1{,}346{,}268$), an AVL tree storing one million keys **can never exceed height $h = 27$** (at most $28$ node comparisons along any root-to-leaf search path!).

</details>

---

## Problem T5. Recursive Call Stack vs. Explicit Stack/Queue Memory Analysis on Balanced and Skewed Trees

### Problem Statement
In 64-bit CPython (where the default call-stack safeguard is `sys.getrecursionlimit() == 1000`), consider traversing all $n = 100{,}000$ nodes of a binary tree across two extreme structural topologies:
- **Topology A:** A nearly perfect, tightly balanced binary tree ($h \approx 16$, maximum leaf-level width $w \approx 50{,}000$).
- **Topology B:** A degenerate single-branch skewed binary tree ($h = 99{,}999$, level width $w = 1$ everywhere), examining both **strictly left-skewed** and **strictly right-skewed** chains.

Analyze and tabulate the peak auxiliary memory footprint and production runtime safety of four traversal implementations:
1. **Recursive DFS** (`inorder_recursive`).
2. **Iterative Pre-order DFS** (`stack` pushing non-null children only).
3. **Iterative In-order DFS** (`stack` sliding along `curr = curr.left`).
4. **Level-order BFS** (`collections.deque`).

<details>
<summary><strong>Detailed Solution</strong></summary>

### 1. Architectural Contrast: CPython Call Frames vs. Heap-Allocated Containers
- **Implicit Call Stack:** Each recursive invocation allocates an interpreter execution frame (`PyFrameObject` / `_PyInterpreterFrame`) storing local bindings, instruction pointers, and exception state ($\approx 150\text{–}400\text{ bytes}$ per level), strictly capped by `sys.getrecursionlimit() == 1000` to prevent C-stack segmentation faults.
- **Explicit Heap Stack (`list`) / Queue (`deque`):** Stores lightweight 8-byte `TreeNode` object pointers directly in dynamically resizable heap memory (scaling safely to gigabytes of RAM), completely unconstrained by the 1,000-frame recursion limit!

### 2. Comparative Complexity & Safety Matrix ($n = 100{,}000$ Nodes)

| Traversal Strategy | Topology A: Balanced ($h \approx 16, w \approx 50{,}000$) | Topology B1: Left-Skewed ($h = 99{,}999, w = 1$) | Topology B2: Right-Skewed ($h = 99{,}999, w = 1$) | Production Safety Verdict |
|:---|:---|:---|:---|:---|
| **1. Recursive DFS** (`inorder_recursive`) | **Tiny:** At most $\sim 17$ call frames ($\approx 4\text{ KB}$). Runs safely. | **CRASH!** Hits depth $1{,}000 \implies$ raises `RecursionError`. | **CRASH!** Hits depth $1{,}000 \implies$ raises `RecursionError`. | ❌ Unsafe on unvalidated trees (e.g., raw BSTs or deep DOM/AST inputs). |
| **2. Iterative Pre-order** (`stack`) | **Optimal:** Peak stack $\le h + 1 \approx 17$ pointers ($\approx 200\text{ B}$). | **Ultra-lean $O(1)$!** Pops node, pushes its sole left child $\implies$ max stack size is **$1$ node**! | **Ultra-lean $O(1)$!** Pops node, pushes its sole right child $\implies$ max stack size is **$1$ node**! | ✅ Exceptionally safe and memory-minimal for pre-order scans. |
| **3. Iterative In-order** (`stack`) | **Optimal:** Peak stack $\le h + 1 \approx 17$ pointers ($\approx 200\text{ B}$). | **$O(n)$ Heap, SAFE:** Pushes all $100{,}000$ pointers ($\approx 0.8\text{ MB}$ on Heap), completes cleanly. | **Ultra-lean $O(1)$!** Pushes 1 node, pops immediately, steps right $\implies$ max stack size **$1$ node**! | ✅ Industry-standard replacement for recursive in-order BST scans. |
| **4. Level-order BFS** (`collections.deque`) | **$O(n)$ Heap:** Bottom level holds $\approx 50{,}000$ pointers in `deque` ($\approx 0.45\text{ MB}$). | **Ultra-lean $O(1)$!** Width $w = 1$ at every level $\implies$ `deque` holds at most **$1$ node**! | **Ultra-lean $O(1)$!** Width $w = 1$ at every level $\implies$ `deque` holds at most **$1$ node**! | ✅ Completely immune to recursion limits; ideal for level/shortest-depth tasks. |

### 3. Engineering Takeaway
- **Golden Rule in Python:** Reserve direct recursion for structures with a mathematically guaranteed logarithmic height invariant (such as **AVL Trees**, where $h < 1.44 \log_2 n \le 45$ even for billions of nodes). Whenever processing arbitrary binary trees, deserialized syntax trees, or unbalanced BSTs, always deploy **explicit-stack iterative DFS** or **`collections.deque` BFS** to eliminate `RecursionError` vulnerabilities in production.

</details>

---

---

# Part 3: Core Data Structures & Operations (Fundamental Operations)

This section builds foundational mastery of **Part 06** by implementing hierarchical data structures **from scratch**: the complete recursive and iterative **Binary Tree Traversal Suite**, core dictionary operations on **Binary Search Trees (BST)**, and a production-grade **Self-Balancing AVL Tree** supporting all four rotations and pruned range queries.

---

## Problem C01. Binary Tree Traversals Suite: Pre-order, In-order, Post-order & Level-order BFS

- **Difficulty:** 🟢 Easy / 🟡 Medium (Comprehensive Recursive & Iterative Suite)
- **Problem ID:** LeetCode 144, 94, 145, 102 | GfG: Preorder, Inorder, Postorder & Level Order Traversal
- **Practice Links:**
  - [LeetCode #144 – Binary Tree Preorder Traversal](https://leetcode.com/problems/binary-tree-preorder-traversal/)
  - [LeetCode #94 – Binary Tree Inorder Traversal](https://leetcode.com/problems/binary-tree-inorder-traversal/)
  - [LeetCode #145 – Binary Tree Postorder Traversal](https://leetcode.com/problems/binary-tree-postorder-traversal/)
  - [LeetCode #102 – Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/)

### Problem Description
Given the `root` of a binary tree `TreeNode(val, left, right)`, implement the complete canonical suite of traversal algorithms:
1. **Pre-order Traversal ($NLR$):** Both recursive and explicit-stack iterative implementations.
2. **In-order Traversal ($LNR$):** Both recursive and explicit-stack (`curr` pointer) iterative implementations.
3. **Post-order Traversal ($LRN$):** Both recursive and true **single-stack** iterative (`last_visited` pointer) implementations achieving genuine $O(h)$ auxiliary space (without resorting to an $O(n)$ reversed pre-order buffer).
4. **Level-order Traversal (BFS):** Group node values level by level into `List[List[int]]` using `collections.deque`.

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Technical Mechanics of Explicit-Stack Iteration
- **Iterative Pre-order:** Push `root` onto `stack`. In each step, `pop()` and record `node.val`, then push **`node.right` first followed by `node.left`** (LIFO ordering ensures `node.left` is processed next).
- **Iterative In-order:** Slide pointer `curr` down the left spine (`while curr: stack.append(curr); curr = curr.left`), `pop()` and record the leftmost node, then transition to `curr = curr.right`.
- **Iterative Post-order (Single Stack):** Inspect `peek_node = stack[-1]`. Only record and pop `peek_node` after its right subtree is either empty (`None`) **or** was the node most recently popped (`last_visited is peek_node.right`); otherwise, descend into `curr = peek_node.right`.
- **Level-order BFS:** Capture `level_size = len(queue)` at the start of each outer `while` iteration to isolate all nodes belonging to the active depth level.

```python
from collections import deque
from typing import List, Optional


class TreeNode:
    def __init__(
        self,
        val: int = 0,
        left: Optional["TreeNode"] = None,
        right: Optional["TreeNode"] = None,
    ) -> None:
        self.val = val
        self.left = left
        self.right = right


# 1. Pre-order Traversal (Root -> Left -> Right)
def preorderRecursive(root: Optional[TreeNode]) -> List[int]:
    result: List[int] = []

    def dfs(node: Optional[TreeNode]) -> None:
        if node is None:
            return
        result.append(node.val)
        dfs(node.left)
        dfs(node.right)

    dfs(root)
    return result


def preorderIterative(root: Optional[TreeNode]) -> List[int]:
    if root is None:
        return []
    result: List[int] = []
    stack: List[TreeNode] = [root]
    while stack:
        node = stack.pop()
        result.append(node.val)
        # Push right child before left child so left is popped first (LIFO)
        if node.right is not None:
            stack.append(node.right)
        if node.left is not None:
            stack.append(node.left)
    return result


# 2. In-order Traversal (Left -> Root -> Right)
def inorderRecursive(root: Optional[TreeNode]) -> List[int]:
    result: List[int] = []

    def dfs(node: Optional[TreeNode]) -> None:
        if node is None:
            return
        dfs(node.left)
        result.append(node.val)
        dfs(node.right)

    dfs(root)
    return result


def inorderIterative(root: Optional[TreeNode]) -> List[int]:
    result: List[int] = []
    stack: List[TreeNode] = []
    curr = root
    while curr is not None or stack:
        while curr is not None:
            stack.append(curr)
            curr = curr.left
        curr = stack.pop()
        result.append(curr.val)
        curr = curr.right
    return result


# 3. Post-order Traversal (Left -> Right -> Root)
def postorderRecursive(root: Optional[TreeNode]) -> List[int]:
    result: List[int] = []

    def dfs(node: Optional[TreeNode]) -> None:
        if node is None:
            return
        dfs(node.left)
        dfs(node.right)
        result.append(node.val)

    dfs(root)
    return result


def postorderIterative(root: Optional[TreeNode]) -> List[int]:
    """Single-stack iterative Post-order achieving strict O(h) auxiliary space."""
    result: List[int] = []
    stack: List[TreeNode] = []
    curr = root
    last_visited: Optional[TreeNode] = None

    while curr is not None or stack:
        if curr is not None:
            stack.append(curr)
            curr = curr.left
        else:
            peek_node = stack[-1]
            if peek_node.right is not None and last_visited is not peek_node.right:
                curr = peek_node.right
            else:
                result.append(peek_node.val)
                last_visited = stack.pop()
    return result


# 4. Level-order Traversal (Breadth-First Search)
def levelOrder(root: Optional[TreeNode]) -> List[List[int]]:
    if root is None:
        return []
    levels: List[List[int]] = []
    queue: deque[TreeNode] = deque([root])

    while queue:
        level_size = len(queue)
        current_level: List[int] = []
        for _ in range(level_size):
            node = queue.popleft()
            current_level.append(node.val)
            if node.left is not None:
                queue.append(node.left)
            if node.right is not None:
                queue.append(node.right)
        levels.append(current_level)
    return levels
```

- **Time Complexity:** $T(n) = \Theta(n)$ across all functions (every node is pushed and popped once).
- **Auxiliary Space (excluding output list):** $S(n) = O(h)$ for all DFS routines; $S(n) = O(w) \le O(n)$ for `levelOrder` BFS (where $w$ is maximum tree width).

</details>

---

## Problem C02. Binary Search Tree Core Operations: Search, Insert & Delete

- **Difficulty:** 🟢 Easy / 🟡 Medium
- **Problem ID:** LeetCode 700, 701, 450 | GfG: Search, Insert & Delete in a BST
- **Practice Links:**
  - [LeetCode #700 – Search in a Binary Search Tree](https://leetcode.com/problems/search-in-a-binary-search-tree/)
  - [LeetCode #701 – Insert into a Binary Search Tree](https://leetcode.com/problems/insert-into-a-binary-search-tree/)
  - [LeetCode #450 – Delete Node in a BST](https://leetcode.com/problems/delete-node-in-a-bst/)

### Problem Description
Given the `root` of a Binary Search Tree (BST) with pairwise distinct integer keys, implement its three foundational dictionary operations:
1. `searchBST(root, val)`: Locate and return the subtree rooted at the node whose key equals `val` (or `None` if absent) using $O(1)$ auxiliary space.
2. `insertIntoBST(root, val)`: Insert a new key `val` at its valid leaf position while preserving the global BST invariant, returning the root.
3. `deleteNode(root, key)`: Delete the node matching `key` (handling all three structural cases: leaf node, single-child node, and two-child node via **In-order Successor**) and return the updated root.

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
- **`searchBST` & `insertIntoBST`:** By walking a single root-to-leaf path iteratively (`val < curr.val` goes left; `val > curr.val` goes right), both routines achieve $O(h)$ runtime with strictly $O(1)$ auxiliary space.
- **`deleteNode`:**
  - Upon locating `root.val == key`:
    - If `root.left is None`, return `root.right` (simultaneously handling Case 1 when `root.right` is also `None` and Case 2 when `root.right` exists).
    - If `root.right is None`, return `root.left` (Case 2).
    - Otherwise (Case 3, two children): locate the minimum node in the right subtree (`successor`), copy `root.val = successor.val`, and recursively delete `successor.val` from `root.right`.

```python
from typing import Optional


def searchBST(root: Optional[TreeNode], val: int) -> Optional[TreeNode]:
    """Iterative BST lookup in O(h) time and O(1) auxiliary space."""
    curr = root
    while curr is not None:
        if val == curr.val:
            return curr
        curr = curr.left if val < curr.val else curr.right
    return None


def insertIntoBST(root: Optional[TreeNode], val: int) -> TreeNode:
    """Iterative BST insertion in O(h) time and O(1) auxiliary space."""
    if root is None:
        return TreeNode(val)
    curr = root
    while True:
        if val < curr.val:
            if curr.left is None:
                curr.left = TreeNode(val)
                break
            curr = curr.left
        elif val > curr.val:
            if curr.right is None:
                curr.right = TreeNode(val)
                break
            curr = curr.right
        else:
            # Duplicate key ignored
            break
    return root


def deleteNode(root: Optional[TreeNode], key: int) -> Optional[TreeNode]:
    """Delete key from BST handling all three structural cases."""
    if root is None:
        return None

    if key < root.val:
        root.left = deleteNode(root.left, key)
    elif key > root.val:
        root.right = deleteNode(root.right, key)
    else:
        # Case 1 (leaf) & Case 2 (single child)
        if root.left is None:
            return root.right
        if root.right is None:
            return root.left

        # Case 3 (two children): replace with In-order Successor (min of right subtree)
        successor = root.right
        while successor.left is not None:
            successor = successor.left

        root.val = successor.val
        root.right = deleteNode(root.right, successor.val)

    return root
```

- **Time Complexity:** $T(n) = O(h)$ across all three operations—expected $O(\log n)$ on randomized insertions, worst-case $O(n)$ on skewed trees.
- **Auxiliary Space:** $O(1)$ for `searchBST` and `insertIntoBST`; $O(h)$ recursion stack for `deleteNode`.

</details>

---

## Problem C03. Self-Balancing AVL Tree Core: Insert, Delete, Rotations & Pruned Range Query

- **Difficulty:** 🟡 Medium / 🔴 Hard (Systems-Grade Data Structure)
- **Platform:** GeeksforGeeks
- **Practice Links:**
  - [GeeksforGeeks – AVL Tree Insertion](https://www.geeksforgeeks.org/problems/avl-tree-insertion/1)
  - [GeeksforGeeks – AVL Tree Deletion](https://www.geeksforgeeks.org/problems/avl-tree-deletion/1)
  - [GeeksforGeeks – Print BST elements in given range](https://www.geeksforgeeks.org/problems/print-bst-elements-in-given-range/1)

### Problem Description
Design an `AVLNode` class (caching edge-based `height`) and a complete self-balancing `AVLTree` class supporting:
1. $O(1)$ structural primitives: `_rotate_left(z)`, `_rotate_right(z)`, and `_rebalance(node)` handling all four imbalance configurations (**LL, RR, LR, RL**).
2. `insert(key, value)` and `delete(key)`: Insert and remove keys while rebalancing ancestors bottom-up in strict worst-case $O(\log n)$ time.
3. `range_query(low, high)`: Return all keys satisfying `low <= key <= high` in ascending order using **BST subtree pruning** in worst-case $O(\log n + k)$ time.

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Core Engineering Invariants
- **Edge-Based Height Convention:** `_height(None) = -1` and a newly allocated leaf starts at `node.height = 0`. Consequently, `1 + max(_height(left), _height(right))` works uniformly without null-branch special cases.
- **Height Update Order During Rotations:** Inside `_rotate_right(z)` (promoting `y = z.left` above `z`), `_update_height(z)` **must execute before** `_update_height(y)` because `y`'s updated height depends directly on its new right child `z`!
- **Deletion Tie-Breaking (`BF == 0` at Child):** Following a deletion, when `bf(z) == +2`, the left child's balance factor `bf(z.left)` can be `+1`, `0`, or `-1`. Testing `if self._balance_factor(node.left) < 0` restricts double LR rotation strictly to `-1`, routing both `+1` and `0` cleanly to a single Right Rotation!

```python
from typing import Any, List, Optional


class AVLNode:
    def __init__(self, key: int, value: Any = None) -> None:
        self.key = key
        self.value = key if value is None else value
        self.left: Optional["AVLNode"] = None
        self.right: Optional["AVLNode"] = None
        self.height: int = 0  # Edge-based height (leaf = 0, None = -1)


class AVLTree:
    def __init__(self) -> None:
        self.root: Optional[AVLNode] = None

    @staticmethod
    def _height(node: Optional[AVLNode]) -> int:
        return -1 if node is None else node.height

    def _update_height(self, node: AVLNode) -> None:
        node.height = 1 + max(self._height(node.left), self._height(node.right))

    def _balance_factor(self, node: Optional[AVLNode]) -> int:
        if node is None:
            return 0
        return self._height(node.left) - self._height(node.right)

    def _rotate_right(self, z: AVLNode) -> AVLNode:
        y = z.left
        assert y is not None
        t3 = y.right
        y.right = z
        z.left = t3
        # Update lower node z strictly before new subtree root y
        self._update_height(z)
        self._update_height(y)
        return y

    def _rotate_left(self, z: AVLNode) -> AVLNode:
        y = z.right
        assert y is not None
        t2 = y.left
        y.left = z
        z.right = t2
        self._update_height(z)
        self._update_height(y)
        return y

    def _rebalance(self, node: AVLNode) -> AVLNode:
        self._update_height(node)
        bf = self._balance_factor(node)

        # Left-heavy (BF == +2)
        if bf > 1:
            if self._balance_factor(node.left) < 0:  # Left-Right (LR) case
                assert node.left is not None
                node.left = self._rotate_left(node.left)
            return self._rotate_right(node)          # Left-Left (LL) case

        # Right-heavy (BF == -2)
        if bf < -1:
            if self._balance_factor(node.right) > 0:  # Right-Left (RL) case
                assert node.right is not None
                node.right = self._rotate_right(node.right)
            return self._rotate_left(node)           # Right-Right (RR) case

        return node

    def search(self, key: int) -> Optional[AVLNode]:
        curr = self.root
        while curr is not None:
            if key == curr.key:
                return curr
            curr = curr.left if key < curr.key else curr.right
        return None

    def insert(self, key: int, value: Any = None) -> None:
        def _insert(node: Optional[AVLNode], k: int, v: Any) -> AVLNode:
            if node is None:
                return AVLNode(k, v)
            if k < node.key:
                node.left = _insert(node.left, k, v)
            elif k > node.key:
                node.right = _insert(node.right, k, v)
            else:
                node.value = k if v is None else v
                return node
            return self._rebalance(node)

        self.root = _insert(self.root, key, value)

    def delete(self, key: int) -> None:
        def _min_node(node: AVLNode) -> AVLNode:
            curr = node
            while curr.left is not None:
                curr = curr.left
            return curr

        def _delete(node: Optional[AVLNode], k: int) -> Optional[AVLNode]:
            if node is None:
                return None
            if k < node.key:
                node.left = _delete(node.left, k)
            elif k > node.key:
                node.right = _delete(node.right, k)
            else:
                if node.left is None:
                    return node.right
                if node.right is None:
                    return node.left
                succ = _min_node(node.right)
                node.key, node.value = succ.key, succ.value
                node.right = _delete(node.right, succ.key)
            return self._rebalance(node)

        self.root = _delete(self.root, key)

    def range_query(self, low: int, high: int) -> List[int]:
        """Ordered range query with subtree pruning in worst-case O(log n + k) time."""
        result: List[int] = []

        def _query(node: Optional[AVLNode]) -> None:
            if node is None:
                return
            if node.key > low:
                _query(node.left)
            if low <= node.key <= high:
                result.append(node.key)
            if node.key < high:
                _query(node.right)

        _query(self.root)
        return result
```

- **Worst-Case Time Complexity:**
  - `search`, `insert`, `delete`: Strictly $O(\log n)$ since $h < 1.44 \log_2(n + 2)$.
  - `range_query(low, high)`: Strictly $O(\log n + k)$, where $k$ is the number of reported keys.
- **Auxiliary Space:** $O(1)$ for `search`; $O(\log n)$ recursion stack for `insert`, `delete`, and `range_query`.

</details>

---

# Part 4: Coding Practice – Easy Level

## Problem 01. Maximum Depth of Binary Tree

- **Difficulty:** 🟢 Easy
- **Problem ID:** LeetCode 104 | GfG: Height of Binary Tree
- **Practice Links:** [LeetCode #104](https://leetcode.com/problems/maximum-depth-of-binary-tree/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/height-of-binary-tree/1)

### Problem Description
Given the `root` of a binary tree, return its **maximum depth**.  
*(Convention Note for LeetCode #104: LeetCode defines "maximum depth" as the **number of nodes** along the longest path from the root node down to the farthest leaf node—so an empty tree returns `0` and a single-node tree returns `1`, related to edge-based height via $\text{maxDepth} = h_{\text{edges}} + 1$).*

**Example:**
```text
Input: root = [3, 9, 20, None, None, 15, 7]
        3
       / \
      9  20
        /  \
       15   7
Output: 3 (longest root-to-leaf path 3 -> 20 -> 15 or 3 -> 20 -> 7 spans 3 nodes)
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
- **Approach 1 (Bottom-Up Divide-and-Conquer DFS):** Base case `root is None` returns `0`; otherwise return `1 + max(maxDepth(root.left), maxDepth(root.right))`.
- **Approach 2 (Iterative Level-Order BFS):** Count levels processed via `collections.deque` to stay completely immune to Python's call-stack recursion limit on deep skewed trees.

```python
from collections import deque
from typing import Optional


def maxDepth(root: Optional[TreeNode]) -> int:
    """Approach 1: Concise bottom-up recursive DFS."""
    if root is None:
        return 0
    return 1 + max(maxDepth(root.left), maxDepth(root.right))


def maxDepthBFS(root: Optional[TreeNode]) -> int:
    """Approach 2: Iterative BFS level counting (immune to RecursionError)."""
    if root is None:
        return 0
    depth = 0
    queue: deque[TreeNode] = deque([root])
    while queue:
        depth += 1
        for _ in range(len(queue)):
            node = queue.popleft()
            if node.left is not None:
                queue.append(node.left)
            if node.right is not None:
                queue.append(node.right)
    return depth
```

- **Time Complexity:** $T(n) = O(n)$ (visits each node once).
- **Auxiliary Space:** $S(n) = O(h)$ for recursive DFS; $S(n) = O(w)$ for BFS.

</details>

---

## Problem 02. Invert Binary Tree

- **Difficulty:** 🟢 Easy
- **Problem ID:** LeetCode 226 | GfG: Mirror Tree
- **Practice Links:** [LeetCode #226](https://leetcode.com/problems/invert-binary-tree/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/mirror-tree/1)

### Problem Description
Given the `root` of a binary tree, invert the tree (swap the left and right child pointers at every node to produce its mirror image) and return its `root`.

**Example:**
```text
Before Inversion:          After Inversion:
       4                         4
     /   \                     /   \
    2     7       ===>        7     2
   / \   / \                 / \   / \
  1   3 6   9               9   6 3   1
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
At every non-null node, swap `node.left` and `node.right`, then recursively (or iteratively using an explicit stack) invert both subtrees.

```python
from typing import List, Optional


def invertTree(root: Optional[TreeNode]) -> Optional[TreeNode]:
    """Recursive binary tree inversion."""
    if root is None:
        return None
    root.left, root.right = invertTree(root.right), invertTree(root.left)
    return root


def invertTreeIterative(root: Optional[TreeNode]) -> Optional[TreeNode]:
    """Explicit-stack iterative binary tree inversion."""
    if root is None:
        return None
    stack: List[TreeNode] = [root]
    while stack:
        node = stack.pop()
        node.left, node.right = node.right, node.left
        if node.left is not None:
            stack.append(node.left)
        if node.right is not None:
            stack.append(node.right)
    return root
```

- **Time Complexity:** $T(n) = O(n)$.
- **Auxiliary Space:** $S(n) = O(h)$.

</details>

---

## Problem 03. Symmetric Tree

- **Difficulty:** 🟢 Easy
- **Problem ID:** LeetCode 101 | GfG: Symmetric Tree
- **Practice Links:** [LeetCode #101](https://leetcode.com/problems/symmetric-tree/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/symmetric-tree/1)

### Problem Description
Given the `root` of a binary tree, check whether it is a mirror of itself (i.e., symmetric around its vertical center axis).

**Example:**
```text
Symmetric (True):          Asymmetric (False):
        1                           1
      /   \                       /   \
     2     2                     2     2
    / \   / \                     \     \
   3   4 4   3                     3     3
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
Two subtrees rooted at `t1` and `t2` are mirror reflections of each other if and only if:
1. Both are `None` (`True`), or both are non-null with `t1.val == t2.val`.
2. **Outer children mirror each other:** `is_mirror(t1.left, t2.right)` holds.
3. **Inner children mirror each other:** `is_mirror(t1.right, t2.left)` holds.

```python
from typing import Optional


def isSymmetric(root: Optional[TreeNode]) -> bool:
    def is_mirror(t1: Optional[TreeNode], t2: Optional[TreeNode]) -> bool:
        if t1 is None and t2 is None:
            return True
        if t1 is None or t2 is None or t1.val != t2.val:
            return False
        return is_mirror(t1.left, t2.right) and is_mirror(t1.right, t2.left)

    return True if root is None else is_mirror(root.left, root.right)
```

- **Time Complexity:** $T(n) = O(n)$ (compares at most $n/2$ mirrored node pairs).
- **Auxiliary Space:** $S(n) = O(h)$.

</details>

---

## Problem 04. Balanced Binary Tree

- **Difficulty:** 🟢 Easy
- **Problem ID:** LeetCode 110 | GfG: Check for Balanced Tree
- **Practice Links:** [LeetCode #110](https://leetcode.com/problems/balanced-binary-tree/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/check-for-balanced-tree/1)

### Problem Description
A binary tree is **height-balanced** (the structural invariant of an AVL tree) if, for **every node** in the tree, the heights of its left and right subtrees differ by at most $1$. Given `root`, determine whether the binary tree is height-balanced in optimal **$O(n)$** time.

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis: Avoiding the $O(n^2)$ Top-Down Trap
- **Naive Top-Down Pitfall:** Calling a separate `height()` helper at every node recomputes subtree heights repeatedly, taking $O(n \log n)$ on balanced trees and $O(n^2)$ on skewed trees.
- **Optimal $O(n)$ Bottom-Up DFS with `-1` Sentinel:** Compute node-count height bottom-up in a single post-order pass. The instant any subtree exhibits `abs(left_h - right_h) > 1`, return the sentinel value **`-1`** and short-circuit immediately up the call stack!

```python
from typing import Optional


def isBalanced(root: Optional[TreeNode]) -> bool:
    def check_height(node: Optional[TreeNode]) -> int:
        if node is None:
            return 0

        left_h = check_height(node.left)
        if left_h == -1:
            return -1  # Short-circuit: left subtree already unbalanced

        right_h = check_height(node.right)
        if right_h == -1:
            return -1  # Short-circuit: right subtree already unbalanced

        if abs(left_h - right_h) > 1:
            return -1  # Current node violates AVL height balance

        return 1 + max(left_h, right_h)

    return check_height(root) != -1
```

- **Time Complexity:** $T(n) = O(n)$ (every node is evaluated at most once).
- **Auxiliary Space:** $S(n) = O(h)$.

</details>

---

## Problem 05. Diameter of Binary Tree

- **Difficulty:** 🟢 Easy
- **Problem ID:** LeetCode 543 | GfG: Diameter of a Binary Tree
- **Practice Links:** [LeetCode #543](https://leetcode.com/problems/diameter-of-binary-tree/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/diameter-of-binary-tree/1)

### Problem Description
The **diameter** of a binary tree is the length (measured in **number of edges**) of the longest simple path between any two nodes in the tree. Note that this path **may or may not pass through the `root`**.

**Example:**
```text
          1
         / \
        2   3
       / \
      4   5
Output: 3 (longest simple path is [4 -> 2 -> 1 -> 3] or [5 -> 2 -> 1 -> 3], spanning 3 edges)
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
Every simple path in a tree has a unique **highest turning-point node** $u$ (the lowest common ancestor of its two endpoints). The longest path whose highest node is $u$ combines the deepest downward path into `u.left` with the deepest downward path into `u.right`:
- Let `depth(node)` return the number of nodes along the longest downward path from `node` (`0` for `None`, `1` for a leaf).
- Then `left_d = depth(node.left)` equals the exact number of edges from `node` down to the deepest leaf in its left subtree, and `right_d = depth(node.right)` equals the exact number of edges down its right subtree.
- Updating `max_diameter = max(max_diameter, left_d + right_d)` at every node in post-order captures the global diameter in a single pass.

```python
from typing import Optional


def diameterOfBinaryTree(root: Optional[TreeNode]) -> int:
    max_diameter = 0

    def depth(node: Optional[TreeNode]) -> int:
        nonlocal max_diameter
        if node is None:
            return 0
        left_d = depth(node.left)
        right_d = depth(node.right)
        # Longest path bending through node spans left_d + right_d edges
        max_diameter = max(max_diameter, left_d + right_d)
        return 1 + max(left_d, right_d)

    depth(root)
    return max_diameter
```

- **Time Complexity:** $T(n) = O(n)$.
- **Auxiliary Space:** $S(n) = O(h)$.

</details>

---

## Problem 06. Range Sum of BST (with Branch Pruning)

- **Difficulty:** 🟢 Easy
- **Problem ID:** LeetCode 938 | GfG: Range Sum of BST
- **Practice Links:** [LeetCode #938](https://leetcode.com/problems/range-sum-of-bst/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/range-sum-of-bst/1)

### Problem Description
Given the `root` of a Binary Search Tree (BST) and two integers `low` and `high`, return the sum of values of all nodes with keys inside the inclusive range `[low, high]`. Exploit the BST ordering invariant to **prune subtrees that cannot intersect the range**.

**Example:**
```text
Input:  root = [10, 5, 15, 3, 7, None, 18], low = 7, high = 15
Output: 32 (keys in [7, 15] are 7 + 10 + 15 = 32; subtrees rooted at 3 and 18 are pruned!)
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis: Subtree Pruning
At any node `node`:
1. If `node.val < low`: Every key in `node.left` is strictly smaller than `node.val < low` $\implies$ **prune `node.left` completely** and search only `node.right`.
2. If `node.val > high`: Every key in `node.right` is strictly greater than `node.val > high` $\implies$ **prune `node.right` completely** and search only `node.left`.
3. Otherwise (`low <= node.val <= high`): Accumulate `node.val` and explore both children.

```python
from typing import List, Optional


def rangeSumBST(root: Optional[TreeNode], low: int, high: int) -> int:
    """Recursive BST range sum with branch pruning."""
    if root is None:
        return 0
    if root.val < low:
        return rangeSumBST(root.right, low, high)
    if root.val > high:
        return rangeSumBST(root.left, low, high)
    return (
        root.val
        + rangeSumBST(root.left, low, high)
        + rangeSumBST(root.right, low, high)
    )


def rangeSumBSTIterative(root: Optional[TreeNode], low: int, high: int) -> int:
    """Explicit-stack iterative BST range sum with branch pruning."""
    total = 0
    stack: List[Optional[TreeNode]] = [root]
    while stack:
        node = stack.pop()
        if node is None:
            continue
        if low <= node.val <= high:
            total += node.val
        if node.val > low:
            stack.append(node.left)
        if node.val < high:
            stack.append(node.right)
    return total
```

- **Time Complexity:** $O(h + k)$—achieving $O(\log n + k)$ on balanced BSTs (worst-case $O(n)$ if all keys lie inside `[low, high]`).
- **Auxiliary Space:** $S(n) = O(h)$.

</details>

---

# Part 5: Coding Practice – Medium Level

## Problem 07. Validate Binary Search Tree

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 98 | GfG: Check for BST
- **Practice Links:** [LeetCode #98](https://leetcode.com/problems/validate-binary-search-tree/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/check-for-bst/1)

### Problem Description
Given the `root` of a binary tree, determine whether it is a **valid Binary Search Tree (BST)**:
- The left subtree of a node contains only nodes with keys **strictly less than** the node's key.
- The right subtree of a node contains only nodes with keys **strictly greater than** the node's key.
- Both the left and right subtrees must also be valid binary search trees.

**Classic Trap Counterexample:**
```text
        10
       /  \
      5    15
          /  \
         6   20
Output: False (6 < 15 holds locally, but 6 sits in the right subtree of 10 while 6 < 10!)
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
Two canonical $O(n)$ verification paradigms exist:
1. **Top-Down Open-Interval Propagation `(low, high)`:** Initialize the root's valid interval to `(-inf, +inf)`. Descending into `node.left` tightens the upper bound to `(low, node.val)`; descending into `node.right` tightens the lower bound to `(node.val, high)`. Any node violating `low < node.val < high` immediately invalidates the BST.
2. **Iterative In-order Monotonicity Check:** A binary tree is a valid BST if and only if its In-order traversal produces a **strictly increasing** sequence (`prev_val < curr.val`).

```python
import math
from typing import List, Optional


def isValidBST(root: Optional[TreeNode]) -> bool:
    """Approach 1: Top-down strict open-interval propagation."""

    def validate(node: Optional[TreeNode], low: float, high: float) -> bool:
        if node is None:
            return True
        if not (low < node.val < high):
            return False
        return validate(node.left, low, node.val) and validate(
            node.right, node.val, high
        )

    return validate(root, -math.inf, math.inf)


def isValidBSTInorder(root: Optional[TreeNode]) -> bool:
    """Approach 2: Iterative In-order strictly increasing verification."""
    stack: List[TreeNode] = []
    curr = root
    prev_val = -math.inf

    while curr is not None or stack:
        while curr is not None:
            stack.append(curr)
            curr = curr.left
        curr = stack.pop()
        if curr.val <= prev_val:
            return False
        prev_val = curr.val
        curr = curr.right

    return True
```

- **Time Complexity:** $T(n) = O(n)$.
- **Auxiliary Space:** $S(n) = O(h)$.

</details>

---

## Problem 08. Kth Smallest Element in a BST

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 230 | GfG: k-th Smallest in BST
- **Practice Links:** [LeetCode #230](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/find-k-th-smallest-element-in-bst/1)

### Problem Description
Given the `root` of a Binary Search Tree (BST) and an integer `k` ($1 \le k \le n$), return the `k`-th smallest value (1-indexed) among all node values in the tree **without flattening all $n$ keys into an auxiliary list**.

**Example:**
```text
Input:  root = [5, 3, 6, 2, 4, None, None, 1], k = 3
Output: 3 (sorted order is 1, 2, 3, 4, 5, 6 -> 3rd smallest element is 3)
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
An **explicit-stack iterative In-order traversal** visits BST nodes in ascending order starting from the global minimum. By decrementing `k -= 1` each time a node is popped and returning immediately upon reaching `k == 0`, we avoid visiting the remaining $n - k$ nodes!
- *(System Design Follow-up:* If the BST undergoes frequent insertions/deletions alongside millions of `kthSmallest` queries, augment each node with an integer `subtree_size`—creating an **Order-Statistic AVL Tree**—to answer `kthSmallest` in worst-case **$O(\log n)$** time!).

```python
from typing import List, Optional


def kthSmallest(root: Optional[TreeNode], k: int) -> int:
    stack: List[TreeNode] = []
    curr = root

    while curr is not None or stack:
        while curr is not None:
            stack.append(curr)
            curr = curr.left

        curr = stack.pop()
        k -= 1
        if k == 0:
            return curr.val

        curr = curr.right

    raise ValueError("k exceeds the total number of nodes in the BST")
```

- **Time Complexity:** $T(n) = O(h + k)$—taking $O(\log n + k)$ on a balanced BST without scanning all $n$ nodes.
- **Auxiliary Space:** $S(n) = O(h)$.

</details>

---

## Problem 09. Lowest Common Ancestor of a Binary Search Tree & General Binary Tree

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 235 (BST) & LeetCode 236 (Binary Tree) | GfG: LCA in a BST & Binary Tree
- **Practice Links:**
  - [LeetCode #235 – Lowest Common Ancestor of a Binary Search Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/)
  - [LeetCode #236 – Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/)

### Problem Description
Given two nodes `p` and `q` present in a tree rooted at `root`, their **Lowest Common Ancestor (LCA)** is defined as the deepest node in the tree that has both `p` and `q` as descendants (where a node is allowed to be a descendant of itself). Implement optimal LCA algorithms for both settings:
1. **On a Binary Search Tree (BST – LeetCode #235):** Achieve $O(h)$ time and $O(1)$ auxiliary space.
2. **On an Arbitrary General Binary Tree (LeetCode #236):** No key ordering and no `parent` pointers, achieving $O(n)$ time.

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
1. **BST Split-Point Search (#235):** Starting from `curr = root`:
   - If both `p.val < curr.val` and `q.val < curr.val`, the LCA lies strictly inside `curr.left`.
   - If both `p.val > curr.val` and `q.val > curr.val`, the LCA lies strictly inside `curr.right`.
   - The very first node where `p` and `q` diverge to opposite sides (or one equals `curr`) is guaranteed to be their LCA!
2. **General Binary Tree Post-Order DFS (#236):**
   - Base case: if `root is None` or `root is p` or `root is q`, return `root`.
   - Query left (`left_hit`) and right (`right_hit`) subtrees recursively.
   - If **both** `left_hit` and `right_hit` are non-null, `p` and `q` reside in distinct subtrees of `root`, making `root` the unique LCA; otherwise propagate whichever result is non-null.

```python
from typing import Optional


def lowestCommonAncestorBST(
    root: Optional[TreeNode], p: TreeNode, q: TreeNode
) -> Optional[TreeNode]:
    """LeetCode #235: Iterative BST split-point LCA in O(h) time and O(1) space."""
    curr = root
    while curr is not None:
        if p.val < curr.val and q.val < curr.val:
            curr = curr.left
        elif p.val > curr.val and q.val > curr.val:
            curr = curr.right
        else:
            return curr
    return None


def lowestCommonAncestorBT(
    root: Optional[TreeNode], p: TreeNode, q: TreeNode
) -> Optional[TreeNode]:
    """LeetCode #236: Bottom-up post-order LCA on an arbitrary Binary Tree in O(n) time."""
    if root is None or root is p or root is q:
        return root

    left_hit = lowestCommonAncestorBT(root.left, p, q)
    right_hit = lowestCommonAncestorBT(root.right, p, q)

    if left_hit is not None and right_hit is not None:
        return root
    return left_hit if left_hit is not None else right_hit
```

- **Complexity Summary:**
  - On BST (#235): $T(n) = O(h)$, $S(n) = O(1)$.
  - On General Binary Tree (#236): $T(n) = O(n)$, $S(n) = O(h)$.

</details>

---

## Problem 10. Construct Binary Tree from Preorder and Inorder Traversal in $O(n)$

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 105 | GfG: Construct Tree from Inorder & Preorder
- **Practice Links:** [LeetCode #105](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/construct-tree-1/1)

### Problem Description
Given two integer arrays `preorder` and `inorder` where `preorder` is the pre-order traversal of a binary tree with distinct values and `inorder` is the in-order traversal of the same tree, construct and return the binary tree in optimal **$O(n)$** time.

**Example:**
```text
Input:  preorder = [3, 9, 20, 15, 7], inorder = [9, 3, 15, 20, 7]
Output: Root 3 with left child 9 and right child 20 (having left child 15, right child 7)
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis: Hash Map Lookup + Advancing Pre-order Cursor
As proven formally in **Problem T1**, achieving linear $\Theta(n)$ runtime requires eliminating both `.index()` scans and subarray slicing:
1. Build a dictionary `inorder_map = {val: idx for idx, val in enumerate(inorder)}` for $O(1)$ root index resolution.
2. Maintain a monotonically advancing cursor `pre_idx` across `preorder`. Because the recursive helper constructs **`root.left` strictly before `root.right`**, consuming `preorder[pre_idx]` sequentially matches the exact `Root -> Left -> Right` layout of `preorder`!

```python
from typing import List, Optional


def buildTree(preorder: List[int], inorder: List[int]) -> Optional[TreeNode]:
    inorder_map = {val: idx for idx, val in enumerate(inorder)}
    pre_idx = 0

    def construct(in_left: int, in_right: int) -> Optional[TreeNode]:
        nonlocal pre_idx
        if in_left > in_right:
            return None

        root_val = preorder[pre_idx]
        pre_idx += 1
        root = TreeNode(root_val)

        mid = inorder_map[root_val]
        # Build left subtree strictly before right subtree to stay aligned with pre_idx
        root.left = construct(in_left, mid - 1)
        root.right = construct(mid + 1, in_right)
        return root

    return construct(0, len(inorder) - 1)
```

- **Time Complexity:** $T(n) = \Theta(n)$.
- **Auxiliary Space:** $S(n) = \Theta(n)$ for `inorder_map` (plus $O(h)$ recursion stack).

</details>

---

## Problem 11. Binary Tree Right Side View & Zigzag Level Order Traversal

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 199 & LeetCode 103 | GfG: Right View of Binary Tree & ZigZag Tree Traversal
- **Practice Links:**
  - [LeetCode #199 – Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view/)
  - [LeetCode #103 – Binary Tree Zigzag Level Order Traversal](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/)
  - [GeeksforGeeks – Right View of Binary Tree](https://www.geeksforgeeks.org/problems/right-view-of-binary-tree/1)

### Problem Description
Given the `root` of a binary tree, apply level-isolated BFS to solve two closely related structural projection problems:
1. `rightSideView(root)` (LeetCode #199): Imagine standing on the right side of the tree; return the values of the nodes visible from top to bottom. *(Classic trap: you cannot simply walk `curr = curr.right`, because a deeper left branch protrudes below a shorter right branch and remains visible from the right!).*
2. `zigzagLevelOrder(root)` (LeetCode #103): Return the zigzag level-order traversal of node values—level 0 from left to right, level 1 from right to left, level 2 from left to right, alternating across all depths.

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
- **`rightSideView`:** In standard left-to-right level-order BFS, the final node dequeued in each level (`i == level_size - 1`) is guaranteed to be the rightmost visible node at that depth!
- **`zigzagLevelOrder`:** Keep standard FIFO node expansion in `queue`, while collecting each level's values into a double-ended `level_deque = deque()`: call `level_deque.append(node.val)` on left-to-right levels and `level_deque.appendleft(node.val)` on right-to-left levels in $O(1)$ per node without list reversals.

```python
from collections import deque
from typing import List, Optional


def rightSideView(root: Optional[TreeNode]) -> List[int]:
    """LeetCode #199: Capture the rightmost node of every BFS depth level."""
    if root is None:
        return []
    view: List[int] = []
    queue: deque[TreeNode] = deque([root])

    while queue:
        level_size = len(queue)
        for i in range(level_size):
            node = queue.popleft()
            if i == level_size - 1:
                view.append(node.val)
            if node.left is not None:
                queue.append(node.left)
            if node.right is not None:
                queue.append(node.right)
    return view


def zigzagLevelOrder(root: Optional[TreeNode]) -> List[List[int]]:
    """LeetCode #103: Alternating zigzag BFS using O(1) double-ended deque appends."""
    if root is None:
        return []
    result: List[List[int]] = []
    queue: deque[TreeNode] = deque([root])
    left_to_right = True

    while queue:
        level_deque: deque[int] = deque()
        for _ in range(len(queue)):
            node = queue.popleft()
            if left_to_right:
                level_deque.append(node.val)
            else:
                level_deque.appendleft(node.val)

            if node.left is not None:
                queue.append(node.left)
            if node.right is not None:
                queue.append(node.right)

        result.append(list(level_deque))
        left_to_right = not left_to_right

    return result
```

- **Time Complexity:** $T(n) = \Theta(n)$ for both functions.
- **Auxiliary Space:** $S(n) = O(w) \le O(n)$ for the BFS queue.

</details>

---

## Problem 12. Balance a Binary Search Tree (In-order + Divide-and-Conquer)

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 1382 | GfG: Normal BST to Balanced BST
- **Practice Links:** [LeetCode #1382](https://leetcode.com/problems/balance-a-binary-search-tree/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/normal-bst-to-balanced-bst/1)

### Problem Description
Given the `root` of an arbitrary Binary Search Tree (which may be heavily unbalanced or completely degenerated into an $O(n)$-height chain), return a **height-balanced** Binary Search Tree containing the exact same node values (at every node, the depths of the two subtrees never differ by more than $1$).

**Example:**
```text
Input (Right-skewed BST, h = 3):      Output (Height-balanced BST, h = 2):
  1                                           2
   \                                         / \
    2                    ===>               1   3
     \                                           \
      3                                           4
       \
        4
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis: Two-Phase $O(n)$ Static Rebalancing
When rebalancing an entire existing BST offline:
- **Phase 1 (Iterative In-order Extraction – $\Theta(n)$):** Traverse the input BST using an explicit-stack iterative In-order scan (safe even if the input BST is a $10^5$-node skewed chain!) to collect all `TreeNode` references in strictly ascending sorted order `sorted_nodes`.
- **Phase 2 (Midpoint Divide-and-Conquer Reconstruction – $\Theta(n)$):** For subarray `sorted_nodes[left..right]`, select `mid = (left + right) // 2` as the subtree root, recursively assign `[left..mid-1]` to `node.left`, and assign `[mid+1..right]` to `node.right`. Because left and right partition sizes differ by at most $1$ everywhere, the resulting BST achieves optimal minimum height $h = \lfloor \log_2 n \rfloor$ while relinking existing `TreeNode` objects in-place!

```python
from typing import List, Optional


def balanceBST(root: Optional[TreeNode]) -> Optional[TreeNode]:
    if root is None:
        return None

    # Phase 1: Extract nodes in sorted order via recursion-safe iterative In-order
    sorted_nodes: List[TreeNode] = []
    stack: List[TreeNode] = []
    curr: Optional[TreeNode] = root
    while curr is not None or stack:
        while curr is not None:
            stack.append(curr)
            curr = curr.left
        curr = stack.pop()
        sorted_nodes.append(curr)
        curr = curr.right

    # Phase 2: Rebuild a minimum-height balanced BST via Divide-and-Conquer
    def build_balanced(left: int, right: int) -> Optional[TreeNode]:
        if left > right:
            return None
        mid = (left + right) // 2
        node = sorted_nodes[mid]
        node.left = build_balanced(left, mid - 1)
        node.right = build_balanced(mid + 1, right)
        return node

    return build_balanced(0, len(sorted_nodes) - 1)
```

- **Time Complexity:** $T(n) = \Theta(n)$ (Phase 1 runs in $\Theta(n)$, Phase 2 runs in $\Theta(n)$).
- **Auxiliary Space:** $S(n) = \Theta(n)$ for the `sorted_nodes` pointer array (Phase 2's recursion depth is bounded by $\lfloor \log_2 n \rfloor + 1 = O(\log n)$).

</details>

---

> © 2026 Dr. Minh Duc Vu – Faculty of Data Science and Artificial Intelligence, National Economics University (NEU).
