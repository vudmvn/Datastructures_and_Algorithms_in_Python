# Part 06: Trees, Binary Search Trees (BST), and Self-Balancing AVL Trees

**Last updated:** December 19, 2026

> **Course:** Data Structures and Algorithms in Python (DSAI1002)  
> **Lecturer:** Dr. Minh Duc Vu (`minhvd@neu.edu.vn`)  
> **Institution:** Faculty of Data Science and Artificial Intelligence – National Economics University (NEU)  
> **Core References:** Narasimha Karumanchi (2020), *Data Structures and Algorithmic Thinking with Python*; Michael T. Goodrich, Roberto Tamassia, & Michael H. Goldwasser (2013), *Data Structures and Algorithms in Python*.

---

## 1. Learning Objectives and Motivation

### 1.1. Learning Objectives

Upon completing this lecture, students will be able to:

- Explain why hierarchical, non-linear data structures overcome the fundamental search–update trade-offs of arrays and linked lists.
- Define and compute core tree metrics—including **depth**, **height**, **degree**, **path length**, and **subtree size**—and convert arbitrary $k$-ary trees into the **Left-Child Right-Sibling (LCRS)** representation.
- Classify **Full (Proper)**, **Complete**, **Perfect**, and **Degenerate (Skewed)** binary trees, prove tight bounds relating node count $n$ and height $h$, and compare array-based versus linked `TreeNode` representations.
- Implement and trace recursive and iterative **Depth-First Traversals** (**Pre-order**, **In-order**, **Post-order**) and **Breadth-First (Level-Order)** traversal, distinguishing $O(h)$ stack space from $O(w)$ queue space.
- Formulate the global **Binary Search Tree (BST)** ordering invariant, avoid local validation pitfalls via range propagation (`is_valid_bst`), and implement `search`, `insert`, `find_min`, `find_max`, `inorder_successor`, and all three cases of `delete` from scratch.
- Prove why **AVL Trees** guarantee $h = O(\log n)$ via the Fibonacci lower bound, execute all four rebalancing rotations (**LL**, **RR**, **LR**, **RL**), and implement a complete `AVLTree` supporting ordered range queries (`range_search`).
- Design a practical **Financial Limit Order Book and Price-Range Liquidity Index** in Python powered by an AVL Tree.

### 1.2. Why Move Beyond Linear Structures?

In earlier parts of DSAI1002, we studied sequential (linear) data structures: **Arrays**, **Linked Lists**, **Stacks**, and **Queues**. Every element in a linear collection has at most one immediate predecessor and one immediate successor. While linear structures excel at sequential scanning or end-point updates, they face an inescapable performance bottleneck when maintaining a **dynamically changing ordered dataset**:

| Linear Structure | Search (`key`) | Insert / Delete | Ordered Range Query `[low, high]` | Core Bottleneck |
|:---|:---:|:---:|:---:|:---|
| **Unsorted Dynamic Array** | $O(n)$ | $O(1)$ amortized at end; $O(n)$ arbitrary | $O(n)$ | Must scan linearly to locate keys or ranges |
| **Sorted Dynamic Array** | $O(\log n)$ (Binary Search) | $O(n)$ | $O(\log n + k)$ | Inserting or deleting shifts up to $n$ contiguous elements |
| **Doubly Linked List** | $O(n)$ | $O(1)$ given pointer; $O(n)$ to locate | $O(n)$ | No $O(1)$ midpoint access, making binary search impossible |

Can we achieve **$O(\log n)$ search**, **$O(\log n)$ insertion**, **$O(\log n)$ deletion**, and **$O(\log n + k)$ ordered range queries** simultaneously? Yes—by bending the 1D chain of pointers into a **2D hierarchical branching structure**: a **balanced search tree**.

Beyond asymptotic speedups, real-world domains are inherently hierarchical:

1. **Operating System File Systems:** Directories (`/home/user/projects/dsal`) branch recursively into subdirectories and files.
2. **HTML / XML Document Object Model (DOM):** Web browsers parse `<html>` into `<body>`, `<div>`, and `<p>` subtrees to compute layout and dispatch events.
3. **Corporate Organizational Charts:** Executive reporting lines form natural multi-way trees (`CEO -> CTO -> Engineering Leads`).
4. **Database Storage Engines:** Relational databases (PostgreSQL, MySQL InnoDB) index millions of rows using multi-way balanced search trees (**B-Trees** and **B+ Trees**) so range predicates (`WHERE price BETWEEN 100 AND 150`) execute in logarithmic disk I/O.
5. **Financial Limit Order Books (LOBs):** Electronic stock and cryptocurrency exchanges maintain active buy (Bid) and sell (Ask) price ticks in balanced trees so matching engines can locate the best quote, insert new limit orders, cancel filled levels, and aggregate market depth within microseconds.

---

## 2. General Trees and Core Terminology

### 2.1. Formal Definition of a Rooted Tree

From a graph-theoretic perspective, a **free tree** is an undirected, connected, acyclic graph $G = (V, E)$ satisfying $|E| = |V| - 1$. In data structures, we work almost exclusively with **rooted trees**, defined recursively:

> **Recursive Definition:** A **rooted tree** $T$ is either empty, or consists of a distinguished node $r$ called the **root** together with a finite set of zero or more disjoint rooted trees $T_1, T_2, \dots, T_k$, called the **subtrees** of $r$, whose roots are connected to $r$ by directed edges.

Consider the following organizational / abstract rooted tree of $n = 10$ nodes:

```text
Level / Depth 0:                 [ A ]                  <-- Root
                               /   |   \
Level / Depth 1:            [B]   [C]   [D]             <-- Children of A (Siblings)
                            / \         /|\
Level / Depth 2:          [E] [F]     [G][H][I]
                              /
Level / Depth 3:            [J]                         <-- Deepest Leaf
```

### 2.2. Core Tree Vocabulary

- **Node:** A fundamental structural unit storing a data payload (`key` / `value`) and references to related nodes.
- **Root:** The unique topmost node with no parent (`A` above). Every non-empty tree has exactly one root.
- **Edge:** A directed link $(u, v)$ from a parent $u$ to a child $v$. A rooted tree with $n \ge 1$ nodes has exactly **$n - 1$ edges** (every node except the root has exactly one incoming edge from its unique parent).
- **Parent and Child:** If $(u, v)$ is a directed edge, $u$ is the **parent** of $v$, and $v$ is a **child** of $u$ (e.g., `B` is the parent of `E` and `F`).
- **Siblings:** Nodes that share the exact same parent (e.g., `{G, H, I}` are siblings under parent `D`; `{F, G}` are *not* siblings).
- **Leaf (External Node):** A node with zero children (`E`, `J`, `C`, `G`, `H`, `I`).
- **Internal Node:** Any node with at least one child (`A`, `B`, `D`, `F`). The root is an internal node unless it is the sole node in the tree.
- **Path and Path Length:** A **path** from node $u_0$ to $u_k$ is a sequence of nodes $\langle u_0, u_1, \dots, u_k \rangle$ such that $u_i$ is the parent of $u_{i+1}$ for $0 \le i < k$. Its **path length** is the number of edges $k$ (e.g., path $\langle A, B, F, J \rangle$ has length $3$). In a tree, there is a *unique* downward path from the root to every node.
- **Ancestor and Descendant:** If there is a path from $u$ to $v$, then $u$ is an **ancestor** of $v$ and $v$ is a **descendant** of $u$. If $u \ne v$, we call them a **proper ancestor** and **proper descendant**.
- **Degree:** The **degree of a node** $\deg(u)$ is the number of children of $u$ ($\deg(A) = 3$, $\deg(F) = 1$, $\deg(J) = 0$). The **degree of a tree** is $\max_{u \in V} \deg(u)$.
- **Subtree:** For any node $u \in T$, the **subtree rooted at $u$** consists of $u$ and all descendants of $u$.

### 2.3. Depth versus Height: Rigorous Mathematical Definitions

Students frequently confuse **depth** and **height**. Remember the directional intuition: **depth looks up to the root** (like ocean depth below sea level), whereas **height looks down to the lowest leaf** (like building height above the ground).

1. **Depth of a node $u$, $\text{depth}(u)$:** The number of edges on the unique path from the root $r$ to $u$:
   $$\text{depth}(u) = \begin{cases} 0 & \text{if } u = r \text{ (root)}, \\ 1 + \text{depth}(\text{parent}(u)) & \text{otherwise.} \end{cases}$$
   In our diagram, $\text{depth}(A) = 0$, $\text{depth}(F) = 2$, and $\text{depth}(J) = 3$. A **level** $d$ is the set of all nodes at depth $d$.

2. **Height of a node $u$, $\text{height}(u)$:** The number of edges on the *longest* downward path from $u$ to a leaf in $u$'s subtree:
   $$\text{height}(u) = \begin{cases} -1 & \text{if } u = \text{None (empty subtree convention)}, \\ 0 & \text{if } u \text{ is a leaf}, \\ 1 + \max_{v \in \text{children}(u)} \text{height}(v) & \text{otherwise.} \end{cases}$$
   In our diagram, $\text{height}(J) = 0$, $\text{height}(F) = 1$, $\text{height}(B) = 2$, $\text{height}(C) = 0$, and $\text{height}(A) = 3$.

3. **Height of a tree $T$, $h(T)$:** Defined as the height of its root, which equals the maximum depth of any node in $T$:
   $$h(T) = \text{height}(r) = \max_{u \in V} \text{depth}(u)$$

> **Convention Note:** Throughout this course (following Goodrich et al. and CLRS), we define path length, depth, and height by **counting edges**. Under this standard convention, a single-node tree has height $0$, and an empty tree has height $-1$. (Some introductory texts count *nodes* instead, shifting heights by $+1$; always verify which convention a problem specifies.)

### 2.4. Left-Child Right-Sibling (LCRS) Representation

How do we store a general tree when nodes can have an arbitrary, variable number of children?
- **Dynamic Child List:** Store `children: list[GeneralTreeNode]` inside each node. Simple and convenient, though each node allocates a dynamic Python list header.
- **Left-Child Right-Sibling (LCRS) Representation:** A classic structural isomorphism that represents *any* general tree using **strictly two pointers per node**:
  1. `first_child` (left pointer): points to the leftmost child of the node.
  2. `next_sibling` (right pointer): points horizontally to the node's immediate right sibling.

```text
General Multi-Way Tree:             Left-Child Right-Sibling (LCRS) Isomorphism:
          [CEO]                                    [CEO]
        /   |   \                                 /
     [CTO][CFO][COO]                           [CTO] -----> [CFO] -----> [COO]
     /   \                                     /
  [AI]  [Data]                              [AI]  -----> [Data]
```

```python
from typing import Any, List, Optional


class GeneralTreeNode:
    """Node in an arbitrary k-ary general tree using a dynamic child list."""

    def __init__(self, val: Any) -> None:
        self.val = val
        self.children: List["GeneralTreeNode"] = []


class LCRSNode:
    """Binary-pointer representation of a general tree (Left-Child Right-Sibling)."""

    def __init__(self, val: Any) -> None:
        self.val = val
        self.first_child: Optional["LCRSNode"] = None
        self.next_sibling: Optional["LCRSNode"] = None


def convert_to_lcrs(root: Optional[GeneralTreeNode]) -> Optional[LCRSNode]:
    """Convert a GeneralTreeNode hierarchy into an LCRS tree in O(n) time."""
    if root is None:
        return None
    lcrs_node = LCRSNode(root.val)
    if root.children:
        lcrs_node.first_child = convert_to_lcrs(root.children[0])
        curr = lcrs_node.first_child
        for child in root.children[1:]:
            assert curr is not None
            curr.next_sibling = convert_to_lcrs(child)
            curr = curr.next_sibling
    return lcrs_node
```

---

## 3. Binary Trees

### 3.1. Definition and Structural Classification

A **Binary Tree** is an ordered rooted tree in which every node has **at most two children**, explicitly distinguished as the **left child** and the **right child**. Even when a node has only a single child, a left child is structurally distinct from a right child!

Four structural archetypes govern complexity proofs across computer science:

```text
1. Full (Proper)           2. Complete                3. Perfect                 4. Degenerate (Skewed)
  (0 or 2 children)         (Left-packed bottom)       (All leaves at depth h)    (1 child per internal node)

        (1)                        (1)                        (1)                        (1)
       /   \                      /   \                      /   \                         \
     (2)   (3)                  (2)   (3)                  (2)   (3)                       (2)
          /   \                /   \  /                   /  \   /  \                        \
        (4)   (5)            (4)  (5)(6)                (4) (5) (6) (7)                      (3)
                                                                                               \
                                                                                               (4)
```

1. **Full (Proper / Strict) Binary Tree:** Every node has either **$0$ children (leaf)** or **$2$ children**. No node has degree $1$. (Examples: Huffman coding trees, arithmetic expression trees with binary operators).
2. **Complete Binary Tree:** Every level $0, 1, \dots, h - 1$ is completely filled, and at the bottom level $h$, all nodes are packed **as far left as possible** with no gaps. (Foundation of the **Binary Heap** in Part 07).
3. **Perfect Binary Tree:** Every internal node has exactly $2$ children *and* all leaf nodes lie at the exact same depth $h$. Every perfect binary tree is simultaneously full and complete, but the converse is false.
4. **Degenerate (Pathological / Skewed) Binary Tree:** Every internal node has exactly $1$ child (all left-skewed, right-skewed, or zig-zagging). Structurally, it degenerates into a singly linked list of height $h = n - 1$, forfeiting all logarithmic benefits.

### 3.2. Fundamental Mathematical Properties

Let $T$ be a non-empty binary tree with $n \ge 1$ nodes and height $h \ge 0$:

- **Property 1 (Maximum Nodes at Depth $d$):** At any depth $d \ge 0$, there are at most **$2^d$ nodes** (proved easily by induction: $2^0 = 1$ at the root, and each node at depth $d-1$ spawns at most $2$ children at depth $d$).
- **Property 2 (Total Nodes Bound Given Height $h$):**
  $$h + 1 \le n \le \sum_{d=0}^{h} 2^d = 2^{h+1} - 1$$
  The lower bound $n = h + 1$ holds for a **degenerate tree** (1 node per level across $h + 1$ levels); the upper bound $n = 2^{h+1} - 1$ holds for a **perfect binary tree**.
- **Property 3 (Height Bounds Given $n$ Nodes):** Inverting Property 2:
  - From $n \le 2^{h+1} - 1 \iff n + 1 \le 2^{h+1}$, taking $\log_2$ yields $h + 1 \ge \log_2(n + 1)$. Since $h$ is an integer, this is equivalent to $h \ge \lfloor \log_2 n \rfloor$.
  - From $n \ge h + 1$, we obtain $h \le n - 1$.
  $$\lfloor \log_2 n \rfloor \le h \le n - 1$$
  Notice the dramatic chasm: for $n = 1{,}000{,}000$ nodes, a complete or perfect binary tree has height $h = \lfloor \log_2(10^6) \rfloor = 19$ edges, whereas a degenerate tree has height $h = 999{,}999$!
- **Property 4 (Leaves vs. Degree-2 Nodes in Full Binary Trees):** In any non-empty binary tree, let $n_0, n_1, n_2$ denote the counts of nodes with $0, 1, 2$ children respectively. Counting total nodes gives $n = n_0 + n_1 + n_2$. Counting total edges by outgoing links gives $|E| = 0\cdot n_0 + 1\cdot n_1 + 2\cdot n_2$, which must equal $n - 1$:
  $$n_1 + 2n_2 = (n_0 + n_1 + n_2) - 1 \implies n_0 = n_2 + 1$$
  In a **full binary tree** ($n_1 = 0$), the number of leaves is always $L = I + 1$, where $I = n_2$ is the number of internal nodes.

### 3.3. Memory Representations: Array versus Linked `TreeNode`

#### A. Implicit Array (Level-Numbering) Representation

We can map binary tree nodes into a $0$-indexed contiguous array `A` by assigning indices level by level from left to right:
- Root resides at `index = 0`.
- For a node at index `i`:
  - **Left child:** `2 * i + 1`
  - **Right child:** `2 * i + 2`
  - **Parent** (for `i > 0`): `(i - 1) // 2`

```text
Complete Tree:             Array Packing (0 wasted slots):
       [10] (0)            Index:   0    1    2    3    4    5
      /    \               Value: [10,  20,  30,  40,  50,  60]
  [20](1)  [30](2)
   /   \    /
[40]  [50][60]
 (3)   (4) (5)

Right-Skewed Tree:         Array Packing (Exponentially sparse!):
  [10] (0)                 Index:   0     1     2     3     4     5     6
     \                     Value: [10, None,   20, None, None, None,   30]
     [20] (2)
        \                  (A right-skewed tree of height h requires an array
        [30] (6)            of size 2^(h+1) - 1 to store only h + 1 items!)
```

Thus, implicit arrays are **ideal for Complete Binary Trees** (such as Binary Heaps—zero pointer overhead, superb CPU cache locality), but **unsuitable for general or dynamically rotated search trees**.

#### B. Linked `TreeNode` Representation

For general binary trees, BSTs, and AVL trees, each node is a heap-allocated Python object holding `val` (or `key`), `left`, and `right` references:

```text
               +------+--------+--------+
       root -> | None |   10   |  *     |
               +--+---+--------+--+-----+
                  |               |
         +--------+               +--------+
         v                                 v
+------+---+------+               +------+----+-----+
| None | 5 | None |               | None | 15 | None|
+------+---+------+               +------+----+-----+
```

```python
from typing import Any, Optional


class TreeNode:
    """Standard linked node for a Binary Tree."""

    def __init__(
        self,
        val: Any,
        left: Optional["TreeNode"] = None,
        right: Optional["TreeNode"] = None,
    ) -> None:
        self.val = val
        self.left = left
        self.right = right
```

---

## 4. Tree Traversal Algorithms

**Traversing** a tree means systematically visiting every node **exactly once** to process its payload. Unlike linear lists that admit only forward or backward scans, binary trees branch in two directions, giving rise to two major traversal paradigms: **Depth-First Search (DFS)** and **Breadth-First Search (BFS)**.

Throughout this section, we trace all algorithms on the following 7-node asymmetric binary tree:

```text
              [ 10 ]             (Depth 0)
             /      \
          [ 5 ]    [ 15 ]        (Depth 1)
          /   \         \
       [ 2 ] [ 7 ]     [ 20 ]    (Depth 2)
                       /
                    [ 18 ]       (Depth 3)
```

### 4.1. Depth-First Traversals: Pre-order, In-order, and Post-order

In DFS, we explore a subtree completely before backtracking. Fixing left-before-right convention, the three classic orders differ solely by *when* the current root node `N` is visited relative to its left subtree `L` and right subtree `R`:

| Traversal | Order | Mnemonic Rule | Classic Applications | Output on Example Tree |
|:---|:---:|:---|:---|:---|
| **Pre-order** | **$N \to L \to R$** | Visit node *before* children | Tree cloning/serialization, prefix expressions, directory tree printing | `[10, 5, 2, 7, 15, 20, 18]` |
| **In-order** | **$L \to N \to R$** | Visit node *between* children | Extracting **sorted order** from a BST, infix arithmetic printing | `[2, 5, 7, 10, 15, 18, 20]` |
| **Post-order** | **$L \to R \to N$** | Visit node *after* children | Bottom-up aggregation (subtree height, directory disk size), postfix evaluation | `[2, 7, 5, 18, 20, 15, 10]` |

#### Recursive Implementations

```python
from typing import Any, List, Optional


def preorder_recursive(root: Optional[TreeNode]) -> List[Any]:
    """Pre-order DFS (Node -> Left -> Right)."""
    result: List[Any] = []

    def _dfs(node: Optional[TreeNode]) -> None:
        if node is None:
            return
        result.append(node.val)  # 1. Visit Node
        _dfs(node.left)          # 2. Traverse Left
        _dfs(node.right)         # 3. Traverse Right

    _dfs(root)
    return result


def inorder_recursive(root: Optional[TreeNode]) -> List[Any]:
    """In-order DFS (Left -> Node -> Right)."""
    result: List[Any] = []

    def _dfs(node: Optional[TreeNode]) -> None:
        if node is None:
            return
        _dfs(node.left)          # 1. Traverse Left
        result.append(node.val)  # 2. Visit Node
        _dfs(node.right)         # 3. Traverse Right

    _dfs(root)
    return result


def postorder_recursive(root: Optional[TreeNode]) -> List[Any]:
    """Post-order DFS (Left -> Right -> Node)."""
    result: List[Any] = []

    def _dfs(node: Optional[TreeNode]) -> None:
        if node is None:
            return
        _dfs(node.left)          # 1. Traverse Left
        _dfs(node.right)         # 2. Traverse Right
        result.append(node.val)  # 3. Visit Node

    _dfs(root)
    return result
```

> **Python Best Practice:** Notice we use a shared `result` list mutated by a closure `_dfs(node)` rather than list concatenation `return [node.val] + preorder(node.left) + preorder(node.right)`. Repeated list concatenation reallocates sublists at each level and degrades worst-case time from $\Theta(n)$ to $\Theta(n^2)$ on skewed trees!

#### Iterative Implementations (Explicit Stack)

Python imposes a default recursion depth limit (`sys.getrecursionlimit() == 1000`). On a deep or skewed tree with $10{,}000$ nodes, recursive DFS raises `RecursionError`. Converting recursion to an **explicit LIFO stack** eliminates call-stack overflow:

```python
def preorder_iterative(root: Optional[TreeNode]) -> List[Any]:
    """Iterative Pre-order (NLR): push right child before left child so left pops first."""
    if root is None:
        return []
    result: List[Any] = []
    stack: List[TreeNode] = [root]
    while stack:
        node = stack.pop()
        result.append(node.val)
        if node.right is not None:
            stack.append(node.right)
        if node.left is not None:
            stack.append(node.left)
    return result


def inorder_iterative(root: Optional[TreeNode]) -> List[Any]:
    """Iterative In-order (LNR): drill down left spine, pop & visit, then step right."""
    result: List[Any] = []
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


def postorder_iterative(root: Optional[TreeNode]) -> List[Any]:
    """Single-stack Iterative Post-order (LRN) tracking last_visited node."""
    result: List[Any] = []
    stack: List[TreeNode] = []
    curr = root
    last_visited: Optional[TreeNode] = None
    while curr is not None or stack:
        if curr is not None:
            stack.append(curr)
            curr = curr.left
        else:
            peek = stack[-1]
            # If right child exists and has not been processed yet, descend right
            if peek.right is not None and last_visited is not peek.right:
                curr = peek.right
            else:
                result.append(peek.val)
                last_visited = stack.pop()
    return result
```

#### Step-by-Step Trace of `inorder_iterative` on the Example Tree

| Step | Left-Spine Push Action | Explicit `stack` (bottom $\to$ top) | Popped & Visited | Next `curr` (`popped.right`) | Accumulated `result` |
|:---:|:---|:---|:---:|:---:|:---|
| 1 | Push `10`, `5`, `2` (`2.left` is `None`) | `[10, 5, 2]` | `2` | `None` | `[2]` |
| 2 | `curr` is `None` (no push) | `[10, 5]` | `5` | `7` | `[2, 5]` |
| 3 | Push `7` (`7.left` is `None`) | `[10, 7]` | `7` | `None` | `[2, 5, 7]` |
| 4 | `curr` is `None` (no push) | `[10]` | `10` | `15` | `[2, 5, 7, 10]` |
| 5 | Push `15` (`15.left` is `None`) | `[15]` | `15` | `20` | `[2, 5, 7, 10, 15]` |
| 6 | Push `20`, then `18` | `[20, 18]` | `18` | `None` | `[2, 5, 7, 10, 15, 18]` |
| 7 | `curr` is `None` (no push) | `[20]` | `20` | `None` | `[2, 5, 7, 10, 15, 18, 20]` |

Notice how maximum stack height was $3$ (`[10, 5, 2]` or `[20, 18]` plus root context), bounded strictly by $h + 1 = 4$.

### 4.2. Breadth-First Traversal: Level-Order Using `collections.deque`

**Breadth-First Search (BFS)** visits nodes depth by depth from top ($d = 0$) to bottom ($d = h$), scanning left to right within each level. Instead of a LIFO stack, BFS relies on a **FIFO queue** (`collections.deque`, where both `append` and `popleft` run in worst-case $O(1)$ time—never use `list.pop(0)`, which costs $O(n)$ per dequeue!).

```python
from collections import deque


def level_order_bfs(root: Optional[TreeNode]) -> List[List[Any]]:
    """Level-by-level Breadth-First Traversal in O(n) time and O(w) space."""
    if root is None:
        return []
    levels: List[List[Any]] = []
    queue: deque[TreeNode] = deque([root])

    while queue:
        level_size = len(queue)  # Snapshot number of nodes at the current depth
        current_level: List[Any] = []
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

On our example tree, `level_order_bfs` produces `[[10], [5, 15], [2, 7, 20], [18]]` (or flattened: `[10, 5, 15, 2, 7, 20, 18]`).

### 4.3. Complexity Analysis: $O(h)$ Stack Space vs. $O(w)$ Queue Space

- **Time Complexity:** Every traversal (Pre-order, In-order, Post-order, Level-order) visits each of the $n$ nodes and traverses each of the $n - 1$ edges a constant number of times. Thus, **time complexity is $\Theta(n)$** across all tree shapes.
- **Auxiliary Space Complexity** (excluding output list):
  - **DFS (Recursive or Explicit Stack):** Holds at most one root-to-leaf path (plus pending right children in explicit pre-order), requiring **$O(h)$ space**, where $h$ is tree height.
  - **BFS (FIFO Queue):** Holds up to two adjacent levels simultaneously, requiring **$O(w)$ space**, where $w$ is the **maximum width** (largest node count at any single depth).

| Tree Geometry | Height $h$ | Max Width $w$ | DFS Auxiliary Space $O(h)$ | BFS Auxiliary Space $O(w)$ | Winner for Memory |
|:---|:---:|:---:|:---:|:---:|:---:|
| **Perfect / Balanced Tree** | $\Theta(\log n)$ | $\lceil n / 2 \rceil = \Theta(n)$ | **$O(\log n)$** | $O(n)$ | **DFS** (exponentially smaller!) |
| **Degenerate / Skewed Chain** | $n - 1 = \Theta(n)$ | $1 = \Theta(1)$ | $O(n)$ | **$O(1)$** | **BFS** (only 1 node in queue!) |

---

## 5. Binary Search Trees (BST)

### 5.1. The Global BST Ordering Invariant and Validation Pitfall

A **Binary Search Tree (BST)** is a binary tree in which each node $u$ stores a comparable key `u.key` (and optional satellite `u.value`) obeying the **Global BST Ordering Invariant**:

> **BST Property:** For *every* node $u$ in the tree:
> 1. **Every** node $x$ in the **left subtree** of $u$ satisfies $x.\text{key} < u.\text{key}$.
> 2. **Every** node $y$ in the **right subtree** of $u$ satisfies $y.\text{key} > u.\text{key}$.

*(Convention on duplicates: Standard dictionary BSTs store distinct keys, updating `u.value` or incrementing a frequency counter `u.count` when an existing key is re-inserted.)*

**Why does an In-order traversal of a BST yield strictly sorted keys?** By induction, In-order visits all keys in `u.left` (all $< u.\text{key}$), then `u.key`, then all keys in `u.right` (all $> u.\text{key}$).

#### The Classic Beginner Pitfall: Local vs. Global Checking

A very common bug is checking only `u.left.key < u.key < u.right.key` at each node. Consider this tree:

```text
          [ 20 ]
         /      \
      [ 10 ]   [ 30 ]
         \
        [ 25 ]    <-- Locally 25 > 10 (looks fine at node 10!),
                      but 25 lies in the LEFT subtree of 20 (25 > 20 -> INVALID BST!)
```

To validate a BST properly in $\Theta(n)$ time and $O(h)$ space, we propagate an open admissible interval `(low, high)` down every recursive call:

```python
import math
from typing import Any, Optional


class BSTNode:
    """Node for a Binary Search Tree storing a comparable key and optional value."""

    def __init__(self, key: Any, value: Any = None) -> None:
        self.key = key
        self.value = key if value is None else value
        self.left: Optional["BSTNode"] = None
        self.right: Optional["BSTNode"] = None


def is_valid_bst(root: Optional[BSTNode]) -> bool:
    """Verify the global BST ordering invariant in O(n) time and O(h) space."""

    def _validate(node: Optional[BSTNode], low: float, high: float) -> bool:
        if node is None:
            return True
        if not (low < node.key < high):
            return False
        return _validate(node.left, low, node.key) and _validate(
            node.right, node.key, high
        )

    return _validate(root, -math.inf, math.inf)
```

### 5.2. Core BST Operations: Search, Insert, Min/Max, Successor, and Delete

#### Searching, Insertion, and Extremes

- **Search (`key`):** Compare `key` with `curr.key`. If equal, return `curr`; if `key < curr.key`, eliminate the entire right subtree and descend left; otherwise descend right. Iterative search uses $O(1)$ space vs. $O(h)$ for recursive search.
- **Insert (`key`):** Follow the exact same search path until hitting a `None` link, and attach the new `BSTNode(key, value)` as a leaf!
- **Minimum & Maximum:** By the BST invariant, the smallest key resides at the leftmost node (follow `.left` until `None`), and the largest key resides at the rightmost node (follow `.right` until `None`).
- **In-order Successor (`key`):** The node with the smallest key strictly greater than `u.key`. Two cases arise:
  - **Case A (`u.right` is not `None`):** The successor is `find_min(u.right)` (go right once, then all the way left).
  - **Case B (`u.right` is `None`):** Walk down from `root` toward `u`, recording the **lowest ancestor** at which we branched **left** (`key < curr.key`). That ancestor is the first key larger than `u.key`!

#### Deletion in a BST: All Three Structural Cases

Deleting a target node `u` is the most delicate BST operation because removing an internal node must not break the BST invariant:

```text
CASE 1: Deleting a Leaf (20)           CASE 2: Deleting Node with 1 Child (30)
Before:            After:              Before:               After:
     [50]               [50]                [50]                  [50]
     /  \               /  \                /  \                  /  \
  [30]  [70]         [30]  [70]          [30]  [70]            [40]  [70]
  /  \                  \                   \                  /  \
[20] [40]               [40]               [40]             [35]  [45]
                                           /  \
                                        [35]  [45]

CASE 3: Deleting Node with 2 Children (50) -> Replace with In-order Successor (60)
Before:                                After copying 60 into root & deleting leaf/1-child 60:
          [ 50 ]  <-- Target                     [ 60 ]
         /      \                               /      \
      [ 30 ]   [ 70 ]                        [ 30 ]   [ 70 ]
              /      \                               /      \
           [ 60 ]   [ 80 ]                        [ 65 ]   [ 80 ]
              \
             [ 65 ]   (60 is min of right subtree, so 60 NEVER has a left child!)
```

Why is **Case 3** guaranteed to terminate cleanly? Because `succ = find_min(u.right)` is the leftmost node in `u.right`, so `succ.left` is **guaranteed to be `None`**. Copying `(succ.key, succ.value)` into `u` preserves `u.left < succ.key < (all remaining keys in u.right)`, and deleting `succ` from `u.right` reduces immediately to Case 1 or Case 2!

### 5.3. Complete From-Scratch `BinarySearchTree` Implementation

```python
class BinarySearchTree:
    """Complete from-scratch Binary Search Tree (BST) implementation."""

    def __init__(self) -> None:
        self.root: Optional[BSTNode] = None

    def search_recursive(self, key: Any) -> Optional[BSTNode]:
        """Recursive BST lookup in O(h) time and O(h) call-stack space."""

        def _search(node: Optional[BSTNode], k: Any) -> Optional[BSTNode]:
            if node is None or node.key == k:
                return node
            if k < node.key:
                return _search(node.left, k)
            return _search(node.right, k)

        return _search(self.root, key)

    def search_iterative(self, key: Any) -> Optional[BSTNode]:
        """Iterative BST lookup in O(h) time and O(1) auxiliary space."""
        curr = self.root
        while curr is not None:
            if key == curr.key:
                return curr
            curr = curr.left if key < curr.key else curr.right
        return None

    def insert(self, key: Any, value: Any = None) -> None:
        """Insert or update (key, value) in O(h) time."""

        def _insert(node: Optional[BSTNode], k: Any, v: Any) -> BSTNode:
            if node is None:
                return BSTNode(k, v)
            if k < node.key:
                node.left = _insert(node.left, k, v)
            elif k > node.key:
                node.right = _insert(node.right, k, v)
            else:
                node.value = k if v is None else v
            return node

        self.root = _insert(self.root, key, value)

    def find_min(self, node: Optional[BSTNode] = None) -> Optional[BSTNode]:
        """Return the minimum-key node in the given subtree (or whole tree)."""
        curr = self.root if node is None else node
        if curr is None:
            return None
        while curr.left is not None:
            curr = curr.left
        return curr

    def find_max(self, node: Optional[BSTNode] = None) -> Optional[BSTNode]:
        """Return the maximum-key node in the given subtree (or whole tree)."""
        curr = self.root if node is None else node
        if curr is None:
            return None
        while curr.right is not None:
            curr = curr.right
        return curr

    def inorder_successor(self, key: Any) -> Optional[BSTNode]:
        """Find the node with the smallest key strictly greater than `key` in O(h) time."""
        successor: Optional[BSTNode] = None
        curr = self.root
        found = False
        while curr is not None:
            if key < curr.key:
                successor = curr  # Candidate ancestor where we branched left
                curr = curr.left
            elif key > curr.key:
                curr = curr.right
            else:
                found = True
                if curr.right is not None:
                    return self.find_min(curr.right)
                break
        return successor if found else None

    def delete(self, key: Any) -> None:
        """Delete `key` from the BST covering all 3 cases in O(h) time."""

        def _delete(node: Optional[BSTNode], k: Any) -> Optional[BSTNode]:
            if node is None:
                return None
            if k < node.key:
                node.left = _delete(node.left, k)
            elif k > node.key:
                node.right = _delete(node.right, k)
            else:
                # Case 1 (leaf) & Case 2 (single child)
                if node.left is None:
                    return node.right
                if node.right is None:
                    return node.left
                # Case 3 (two children): replace with in-order successor
                succ = self.find_min(node.right)
                assert succ is not None
                node.key, node.value = succ.key, succ.value
                node.right = _delete(node.right, succ.key)
            return node

        self.root = _delete(self.root, key)
```

### 5.4. Complexity Analysis and Sorted-Input Degeneration

Every single-key BST operation (`search`, `insert`, `find_min`, `find_max`, `inorder_successor`, `delete`) walks down a single root-to-leaf path, executing in **$O(h)$ time**:

- **Average Case (Random Insertion Permutations):** If $n$ distinct keys are inserted in uniformly random order, a classic theorem (analogous to randomized Quicksort pivots) proves that expected height satisfies $\mathbb{E}[h] = \Theta(\log n)$ (specifically $\approx 2.99 \log_2 n$), yielding **$O(\log n)$ expected time** per operation.
- **Worst Case (Sorted or Nearly Sorted Input):** Ironically, feeding *clean, pre-sorted* data—such as chronological transaction IDs or ascending timestamps `[10, 20, 30, 40, 50]`—into an unbalanced BST produces a **right-skewed degenerate chain** of height $h = n - 1$:

```text
Inserting [50, 20, 70, 10, 30] -> Balanced (h = 2)    Inserting [10, 20, 30, 40, 50] -> Skewed (h = 4)
              [50]                                      [10]
             /    \                                        \
          [20]    [70]                                     [20]
          /  \                                                \
       [10]  [30]                                             [30] -> [40] -> [50]  (O(n) per lookup!)
```

In production databases and financial engines where sequential timestamps or monotonic prices are routine, worst-case $\Theta(n)$ degradation is unacceptable. We need a tree that **rebalances itself automatically**.

---

## 6. Self-Balancing AVL Trees

### 6.1. The AVL Balance Factor and Fibonacci Height Proof

Invented in 1962 by Soviet mathematicians Georgy **A**delson-**V**elsky and Evgenii **L**andis, the **AVL Tree** was the first self-balancing binary search tree in computer science.

> **AVL Balance Invariant:** An AVL tree is a BST in which, for **every** node $u$, the **Balance Factor** $BF(u)$—defined as the height difference between its left and right subtrees—has magnitude at most $1$:
> $$BF(u) = \text{height}(u.\text{left}) - \text{height}(u.\text{right}) \in \{-1, 0, +1\}$$
> *(Recall our convention: $\text{height}(\text{None}) = -1$ and $\text{height}(\text{leaf}) = 0$.)*
> - $BF(u) = +1$: left-heavy by 1 edge.
> - $BF(u) = 0$: perfectly height-balanced at $u$.
> - $BF(u) = -1$: right-heavy by 1 edge.
> - $|BF(u)| \ge 2$: **unbalanced**—must be restored immediately via **tree rotations**.

#### Why Does $|BF(u)| \le 1$ Guarantee $h = O(\log n)$? (Fibonacci Lower Bound)

Instead of asking *"How tall can an $n$-node AVL tree be?"*, ask the dual question: *"What is the **minimum** number of nodes $N(h)$ required to build a valid AVL tree of height $h$?"*

- For $h = 0$: a single root node suffices, so $N(0) = 1$.
- For $h = 1$: a root with one child suffices, so $N(1) = 2$.
- For any $h \ge 2$: the root must have at least one subtree of height $h - 1$ (to achieve overall height $h$). To minimize total nodes while keeping $|BF(\text{root})| \le 1$, the other subtree can be as short as height $h - 2$, yielding the recurrence:
  $$N(h) = 1 + N(h - 1) + N(h - 2)$$

Compare this directly with the **Fibonacci sequence** ($F_1 = 1, F_2 = 1, F_3 = 2, F_4 = 3, F_5 = 5, F_6 = 8, \dots$):
- $N(0) = 1 = F_3 - 1$, $N(1) = 2 = F_4 - 1$, $N(2) = 4 = F_5 - 1$, $N(3) = 7 = F_6 - 1$.
- By induction, $N(h) = F_{h+3} - 1$. Using Binet's asymptotic bound $F_k > \frac{\varphi^k}{\sqrt{5}} - 1$ where the golden ratio is $\varphi = \frac{1 + \sqrt{5}}{2} \approx 1.61803$:
  $$n \ge N(h) = F_{h+3} - 1 \implies \varphi^{h+3} \lesssim \sqrt{5}(n + 2) \implies h < 1.4404 \log_2(n + 2) - 0.328$$

*(Quick elementary bound without Fibonacci: unrolling once gives $N(h) = 1 + N(h-1) + N(h-2) > 2 N(h-2)$, so $N(h)$ more than doubles every 2 levels: $n \ge N(h) > 2^{\lfloor h/2 \rfloor} \implies h < 2 \log_2 n + 2 = O(\log n)$!)*

Even for $n = 1{,}000{,}000$ keys inserted in strictly sorted order, an AVL tree's height **never exceeds $28$**!

### 6.2. The Four Imbalance Cases and $O(1)$ Tree Rotations

Suppose an insertion or deletion causes some ancestor $z$ (the **lowest unbalanced ancestor** on the backtracking path) to reach $|BF(z)| = 2$. Let $y$ be the taller child of $z$, and $x$ be the taller direction into which the imbalance leans. Notice that **a rotation rewires only $2$ or $3$ pointers in $O(1)$ time while strictly preserving the BST In-order sequence** $T_1 < x < T_2 < y < T_3 < z < T_4$!

#### Case 1: Left-Left (LL) Imbalance $\implies$ Single Right Rotation (`rotate_right(z)`)
Occurs when $BF(z) = +2$ and $BF(y) \ge 0$ (outer left subtree is heavy):

```text
      z (BF=+2)                                y (BF=0 or -1)
     / \                                      / \
    y   T4     --- Right Rotate(z) --->      x   z
   / \                                      / \ / \
  x   T3                                   T1 T2 T3 T4
 / \
T1  T2         In-order preserved: T1 < x < T2 < y < T3 < z < T4
```

#### Case 2: Right-Right (RR) Imbalance $\implies$ Single Left Rotation (`rotate_left(z)`)
Mirror image of LL: occurs when $BF(z) = -2$ and $BF(y) \le 0$ (outer right subtree is heavy):

```text
  z (BF=-2)                                    y (BF=0 or +1)
 / \                                          / \
T1  y          --- Left Rotate(z) ---->      z   x
   / \                                      / \ / \
  T2  x                                    T1 T2 T3 T4
     / \
    T3  T4     In-order preserved: T1 < z < T2 < y < T3 < x < T4
```

#### Case 3: Left-Right (LR) Imbalance $\implies$ Left-Right Double Rotation
Occurs when $BF(z) = +2$ and $BF(y) = -1$ (inner zig-zag heavy subtree rooted at $x$). A single right rotation on $z$ alone fails because $x$ would simply shift to the right side with height unchanged! Instead, we straighten the zig-zag first by **Left-Rotating $y$**, converting LR into LL, and then **Right-Rotating $z$**:

```text
      z (+2)                         z (+2)                          x (0)
     / \                            / \                            /   \
    y (-1) T4  -- LeftRot(y) -->   x   T4  -- RightRot(z) -->     y     z
   / \                            / \                            / \   / \
  T1  x                          y   T3                         T1 T2 T3 T4
     / \                        / \
    T2  T3                     T1  T2      In-order: T1 < y < T2 < x < T3 < z < T4
```

#### Case 4: Right-Left (RL) Imbalance $\implies$ Right-Left Double Rotation
Mirror image of LR: occurs when $BF(z) = -2$ and $BF(y) = +1$ (inner zig-zag at $x$). First **Right-Rotate $y$**, then **Left-Rotate $z$**:

```text
  z (-2)                         z (-2)                              x (0)
 / \                            / \                                /   \
T1  y (+1)   -- RightRot(y) -> T1  x       -- LeftRot(z) --->     z     y
   / \                            / \                            / \   / \
  x   T4                         T2  y                          T1 T2 T3 T4
 / \                                / \
T2  T3                             T3  T4  In-order: T1 < z < T2 < x < T3 < y < T4
```

### 6.3. Complete From-Scratch `AVLTree` Implementation (with Pruned `range_search`)

To compute $BF(u)$ in $O(1)$ time without recomputing subtree heights from scratch ($O(n)$), every `AVLNode` caches its integer `height` attribute and updates it bottom-up after pointer changes.

Furthermore, we implement **`range_search(low, high)`** using **BST Subtree Pruning**:
- Only recurse into `node.left` if `node.key > low` (otherwise every key in `node.left` is $< \text{low}$, so we prune the entire left subtree!).
- Collect `(node.key, node.value)` if `low <= node.key <= high`.
- Only recurse into `node.right` if `node.key < high` (otherwise prune the entire right subtree!).

This visits at most two boundary paths of length $O(\log n)$ plus the $k$ nodes inside `[low, high]`, running in **$O(\log n + k)$ worst-case time**!

```python
from typing import Any, List, Optional, Tuple


class AVLNode:
    """Node in a self-balancing AVL Tree with cached edge-based height."""

    def __init__(self, key: Any, value: Any = None) -> None:
        self.key = key
        self.value = key if value is None else value
        self.left: Optional["AVLNode"] = None
        self.right: Optional["AVLNode"] = None
        self.height: int = 0  # Leaf height = 0; None height = -1


class AVLTree:
    """Complete from-scratch AVL Tree supporting insert, delete, search, and range_search."""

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
        # Crucial: update lower node z BEFORE new subtree root y!
        self._update_height(z)
        self._update_height(y)
        return y

    def _rotate_left(self, z: AVLNode) -> AVLNode:
        y = z.right
        assert y is not None
        t2 = y.left
        y.left = z
        z.right = t2
        # Crucial: update lower node z BEFORE new subtree root y!
        self._update_height(z)
        self._update_height(y)
        return y

    def _rebalance(self, node: AVLNode) -> AVLNode:
        self._update_height(node)
        bf = self._balance_factor(node)

        # Left-heavy (BF == +2)
        if bf > 1:
            if self._balance_factor(node.left) < 0:  # Case 3: Left-Right (LR)
                assert node.left is not None
                node.left = self._rotate_left(node.left)
            return self._rotate_right(node)          # Case 1: Left-Left (LL)

        # Right-heavy (BF == -2)
        if bf < -1:
            if self._balance_factor(node.right) > 0:  # Case 4: Right-Left (RL)
                assert node.right is not None
                node.right = self._rotate_right(node.right)
            return self._rotate_left(node)           # Case 2: Right-Right (RR)

        return node

    def search(self, key: Any) -> Optional[AVLNode]:
        """Lookup `key` in worst-case O(log n) time and O(1) space."""
        curr = self.root
        while curr is not None:
            if key == curr.key:
                return curr
            curr = curr.left if key < curr.key else curr.right
        return None

    def find_min(self, node: Optional[AVLNode] = None) -> Optional[AVLNode]:
        """Return minimum-key node in worst-case O(log n) time."""
        curr = self.root if node is None else node
        if curr is None:
            return None
        while curr.left is not None:
            curr = curr.left
        return curr

    def find_max(self, node: Optional[AVLNode] = None) -> Optional[AVLNode]:
        """Return maximum-key node in worst-case O(log n) time."""
        curr = self.root if node is None else node
        if curr is None:
            return None
        while curr.right is not None:
            curr = curr.right
        return curr

    def insert(self, key: Any, value: Any = None) -> None:
        """Insert or update (key, value) and rebalance in worst-case O(log n) time."""

        def _insert(node: Optional[AVLNode], k: Any, v: Any) -> AVLNode:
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

    def delete(self, key: Any) -> None:
        """Delete `key` and rebalance ancestors in worst-case O(log n) time."""

        def _delete(node: Optional[AVLNode], k: Any) -> Optional[AVLNode]:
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
                succ = self.find_min(node.right)
                assert succ is not None
                node.key, node.value = succ.key, succ.value
                node.right = _delete(node.right, succ.key)
            return self._rebalance(node)

        self.root = _delete(self.root, key)

    def range_search(self, low: Any, high: Any) -> List[Tuple[Any, Any]]:
        """Return all (key, value) pairs with low <= key <= high in sorted order in O(log n + k) time."""
        results: List[Tuple[Any, Any]] = []

        def _query(node: Optional[AVLNode]) -> None:
            if node is None:
                return
            if node.key > low:
                _query(node.left)
            if low <= node.key <= high:
                results.append((node.key, node.value))
            if node.key < high:
                _query(node.right)

        _query(self.root)
        return results
```

> **Subtlety Between Insertion and Deletion Rebalancing:**  
> - After an **`insert`**, fixing the *first* unbalanced ancestor $z$ restores the subtree's original pre-insertion height, so **at most 1 rotation (single or double)** is ever performed across the entire tree!  
> - After a **`delete`**, rebalancing at $z$ can shrink $z$'s height by $1$, propagating an imbalance upward to $z$'s ancestors. Consequently, deletion may perform up to **$O(\log n)$ rotations** along the backtracking path—still strictly $O(\log n)$ total time! Also note that after deletion, `BF(z.left)` can equal `0` when `BF(z) == +2`; our condition `if self._balance_factor(node.left) < 0` properly routes `BF == 0` to a single Right Rotation (Case 1).

### 6.4. Comprehensive Data Structure Comparison

| Operation / Metric | Unsorted Array (`list`) | Sorted Array | Singly Linked List | Unbalanced BST (Avg / **Worst**) | **AVL Tree (Worst-Case)** |
|:---|:---:|:---:|:---:|:---:|:---:|
| **Search (`key`)** | $O(n)$ | $O(\log n)$ | $O(n)$ | $O(\log n)$ / **$O(n)$** | **$O(\log n)$** |
| **Insert (`key`)** | $O(1)$ amortized | $O(n)$ | $O(1)$ at head; $O(n)$ sorted | $O(\log n)$ / **$O(n)$** | **$O(\log n)$** |
| **Delete (`key`)** | $O(n)$ | $O(n)$ | $O(n)$ | $O(\log n)$ / **$O(n)$** | **$O(\log n)$** |
| **Find Min / Max** | $O(n)$ | $O(1)$ | $O(n)$ ($O(1)$ if sorted) | $O(\log n)$ / **$O(n)$** | **$O(\log n)$** |
| **Successor / Predecessor** | $O(n)$ | $O(\log n)$ ($O(1)$ by index) | $O(n)$ | $O(\log n)$ / **$O(n)$** | **$O(\log n)$** |
| **Range Query `[low, high]`** | $O(n + k \log k)$ (if sorted output) | $O(\log n + k)$ | $O(n)$ | $O(\log n + k)$ / **$O(n)$** | **$O(\log n + k)$** |
| **Per-Element Extra Memory** | Low (over-allocation buffer) | Low | 1 pointer | 2 pointers | 2 pointers + `height` int |

---

## 7. Practical Finance and E-Commerce Application: AVL Limit Order Book & Price-Range Index

### 7.1. Problem Context in Quantitative Finance & E-Commerce

In electronic stock exchanges (NASDAQ, London Stock Exchange) and e-commerce dynamic marketplace engines, thousands of **Limit Orders** arrive and cancel every second at discrete price ticks. An active **Limit Order Book (LOB)** maintains two sides:
1. **Bid Book (Buyers):** Traders willing to buy at or below a specified price. The **Best Bid** is the *highest* buy price (`find_max`).
2. **Ask Book (Sellers):** Traders willing to sell at or above a specified price. The **Best Ask** is the *lowest* sell price (`find_min`).

Why is a standard Python `dict` (Hash Table) insufficient for an Order Book or E-Commerce Price Catalog?
- A hash table gives $O(1)$ average lookup for an *exact* price (`129.0`), **but destroys key ordering**: finding the Best Bid/Ask, finding the next best price tick after a level is exhausted (`inorder_successor`), or querying **market depth within a price slippage band** `[128.0, 129.2]` would force an $O(P)$ full table scan across all $P$ active price levels!
- An **AVL Tree** indexes $P$ active price levels so that:
  - Adding volume or canceling an exhausted price tick takes guaranteed **$O(\log P)$ worst-case time** (even when prices trend monotonically upward during a market rally!).
  - Best Bid, Best Ask, and Bid-Ask Spread take **$O(\log P)$** (or $O(1)$ if cached alongside $O(\log P)$ updates).
  - **Price-Band Liquidity Queries** (`query_liquidity_band(low, high)`) compute total share volume and notional capital inside any price interval in **$O(\log P + k)$** time!

### 7.2. Runnable Python Implementation: `LimitOrderBook`

```python
class LimitOrderBook:
    """
    AVL-backed Financial Limit Order Book & Price-Range Liquidity Index.
    Each AVL node represents an active price tick: key = price, value = aggregated share volume.
    """

    def __init__(self, ticker: str) -> None:
        self.ticker = ticker
        self.bids = AVLTree()  # Buy price levels
        self.asks = AVLTree()  # Sell price levels

    def _select_side(self, side: str) -> AVLTree:
        side_norm = side.upper()
        if side_norm not in ("BUY", "SELL"):
            raise ValueError(f"Invalid order side: {side!r}. Expected 'BUY' or 'SELL'.")
        return self.bids if side_norm == "BUY" else self.asks

    def add_limit_order(self, side: str, price: float, volume: int) -> None:
        """Add `volume` shares at `price` tick in O(log P) worst-case time."""
        if price <= 0 or volume <= 0:
            raise ValueError("Price and volume must be strictly positive.")
        book = self._select_side(side)
        node = book.search(price)
        updated_volume = volume + (node.value if node is not None else 0)
        book.insert(price, updated_volume)

    def cancel_or_fill(self, side: str, price: float, volume: int) -> int:
        """
        Reduce volume at `price` due to cancellation or execution.
        Automatically removes the price node from the AVL tree if remaining volume hits 0.
        """
        book = self._select_side(side)
        node = book.search(price)
        if node is None:
            return 0
        removed = min(node.value, volume)
        remaining = node.value - removed
        if remaining == 0:
            book.delete(price)
        else:
            book.insert(price, remaining)
        return removed

    def best_quote_and_spread(
        self,
    ) -> Tuple[Optional[Tuple[float, int]], Optional[Tuple[float, int]], Optional[float]]:
        """Return (best_bid, best_ask, bid_ask_spread) in O(log P) time."""
        max_bid = self.bids.find_max()
        min_ask = self.asks.find_min()
        best_bid = (max_bid.key, max_bid.value) if max_bid is not None else None
        best_ask = (min_ask.key, min_ask.value) if min_ask is not None else None
        spread = (
            round(best_ask[0] - best_bid[0], 4)
            if (best_bid is not None and best_ask is not None)
            else None
        )
        return best_bid, best_ask, spread

    def query_liquidity_band(
        self, side: str, low_price: float, high_price: float
    ) -> Tuple[int, float, List[Tuple[float, int]]]:
        """
        Aggregate total share volume and notional value within [low_price, high_price]
        in O(log P + k) time via pruned AVL range search.
        """
        book = self._select_side(side)
        levels = book.range_search(low_price, high_price)
        total_shares = sum(vol for _, vol in levels)
        total_notional = sum(px * vol for px, vol in levels)
        return total_shares, total_notional, levels


if __name__ == "__main__":
    lob = LimitOrderBook("TECH")

    # Populate Bid ticks (even if arriving in ascending rally order, AVL stays balanced!)
    for px, vol in [(127.5, 1500), (128.0, 800), (128.5, 500), (129.0, 1200), (129.2, 400)]:
        lob.add_limit_order("BUY", px, vol)

    # Populate Ask ticks
    for px, vol in [(129.5, 600), (129.8, 900), (130.0, 2000), (130.5, 1100)]:
        lob.add_limit_order("SELL", px, vol)

    # New buyer adds 300 shares at existing 129.0 tick; market buyer sweeps entire 129.5 Ask tick
    lob.add_limit_order("BUY", 129.0, 300)
    lob.cancel_or_fill("SELL", 129.5, 600)

    best_bid, best_ask, spread = lob.best_quote_and_spread()
    shares, notional, depth = lob.query_liquidity_band("BUY", 128.0, 129.2)

    print(f"Best Bid: {best_bid} | Best Ask: {best_ask} | Spread: {spread}")
    # Output: Best Bid: (129.2, 400) | Best Ask: (129.8, 900) | Spread: 0.6
    print(f"Bid Depth [128.0, 129.2]: {shares} shares, Notional = ${notional:,.2f}")
    # Output: Bid Depth [128.0, 129.2]: 3200 shares, Notional = $411,830.00
    print(f"Ordered Levels: {depth}")
    # Output: Ordered Levels: [(128.0, 800), (128.5, 500), (129.0, 1500), (129.2, 400)]
```

*Note on E-Commerce Adaptation:* The exact same `AVLTree.range_search(low_price, high_price)` powers an e-commerce product price filter (`Filter products: $50 – $120`), storing a list of product SKUs as `node.value` at each distinct price point!

---

## 8. Summary Checklist and Analytical Review Questions

### 8.1. Mastery Self-Check Checklist

- [ ] I can clearly distinguish **depth** (edges upward to the root) from **height** (longest downward edge count to a leaf) and apply $\text{height}(\text{None}) = -1$.
- [ ] I can convert an arbitrary $k$-ary general tree into a binary-pointer **Left-Child Right-Sibling (LCRS)** representation.
- [ ] I can distinguish **Full**, **Complete**, **Perfect**, and **Degenerate** binary trees and derive $\lfloor \log_2 n \rfloor \le h \le n - 1$.
- [ ] I can implement **Pre-order**, **In-order**, and **Post-order** both recursively and iteratively, as well as **Level-order BFS** with `collections.deque`.
- [ ] I can explain why local child checks fail to validate a BST and implement `is_valid_bst` using `(low, high)` interval bounds.
- [ ] I can trace and code all three **BST deletion cases**, explaining why a two-child node's in-order successor never has a left child.
- [ ] I can derive the Fibonacci height recurrence $N(h) = 1 + N(h-1) + N(h-2)$ for **AVL Trees** and execute **LL, RR, LR, and RL** rotations by hand and in code.

### 8.2. Analytical and Complexity Review Questions

1. **DFS Stack vs. BFS Queue Trade-off:** Suppose you must search for a node satisfying a predicate in (a) a perfect binary tree of $2^{20} - 1 \approx 10^6$ nodes, and (b) a single-branch skewed tree of $10^5$ nodes in Python. Compare recursive DFS, iterative DFS, and `deque`-based BFS in terms of peak memory consumption and Python `RecursionError` risk.
2. **Tree Reconstruction Uniqueness:** Can a binary tree be uniquely reconstructed given *only* its Pre-order and Post-order traversal sequences (assuming distinct keys)? If not, construct a smallest counterexample of two structurally distinct binary trees sharing the same Pre-order and Post-order sequences, and explain why adding the **In-order** sequence resolves the ambiguity.
3. **Symmetric BST Deletion Bias:** In Case 3 of BST deletion, always replacing a two-child node with its *in-order successor* (from the right subtree) over millions of random interleaved insertions and deletions causes the tree's average height to drift from $\Theta(\log n)$ toward $\Theta(\sqrt{n})$ (Hibbard's theorem). Intuitively, why does one-sided replacement create structural asymmetry, and how might alternating between the in-order predecessor and successor mitigate it?
4. **AVL Insertion vs. Deletion Rotation Counts:** Prove why inserting a single key into an AVL tree requires **at most one** rebalancing rotation (either one single rotation or one double rotation), whereas deleting a single key can trigger $\Theta(\log n)$ rotations cascading all the way up to the root. Construct a small 7-to-12 node AVL tree where a single deletion triggers 2 rotations.
5. **Subtree Pruning Complexity in `range_search`:** Prove that `AVLTree.range_search(low, high)` visits $O(\log n + k)$ nodes in the worst case, where $k$ is the number of keys inside `[low, high]`. Hint: classify every visited node as either (i) lying on the search boundary path for `low`, (ii) lying on the search boundary path for `high`, or (iii) having its entire internal traversal fall inside `[low, high]`.
6. **AVL Trees vs. Hash Tables in Financial Systems:** A teammate proposes replacing the AVL trees in `LimitOrderBook` with Python's built-in `dict` (`price -> volume`) because `dict` lookup and insertion are $O(1)$ on average compared to $O(\log P)$ in an AVL tree. Analyze under what workload `dict` fails catastrophically (consider adversarial hash collisions, best-quote updates after top-of-book cancellations, and price-band liquidity queries).

---

> © 2026 Dr. Minh Duc Vu – Faculty of Data Science and Artificial Intelligence, National Economics University (NEU).
