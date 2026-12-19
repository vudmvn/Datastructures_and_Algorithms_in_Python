# Part 07: Priority Queues, Binary Heaps & Heap Sort

**Last updated:** December 19, 2026

> **Course:** DSAI1002 – Data Structures and Algorithms in Python  
> **Lecturer:** Dr. Minh Duc Vu (`minhvd@neu.edu.vn`)  
> **Institution:** Faculty of Data Science and Artificial Intelligence, National Economics University (NEU)

---

## 1. Learning Objectives & The Priority Queue Abstract Data Type (ADT)

### 1.1. Learning Objectives

Upon completing this lecture, students will be able to:

- Explain why standard First-In, First-Out (FIFO) queues fail when elements have heterogeneous urgency or priority, and formalize the **Priority Queue Abstract Data Type (ADT)**.
- Distinguish the two defining invariants of a **Binary Heap**: the **Structural Property** (*Complete Binary Tree*) and the **Heap-Order Property** (*Min-Heap* vs. *Max-Heap*).
- Map a complete binary tree onto a compact 0-based dynamic array without explicit node pointers, deriving parent/child index formulas and explaining its superior CPU cache locality.
- Trace and analyze **Up-Heap Bubbling** (`_sift_up`), **Down-Heap Bubbling** (`_sift_down`), and **Indexed Priority Updates** (`decrease_key` / `increase_key`) in $O(\log n)$ worst-case time.
- Prove mathematically why **Floyd's Bottom-Up `heapify`** constructs a valid binary heap from an arbitrary array of $n$ elements in linear $O(n)$ time rather than $O(n \log n)$.
- Implement object-oriented `MinHeap`, `MaxHeap`, and `IndexedMinPQ` classes from scratch, and apply Python's built-in `heapq` module safely with tuple tie-breaking, streaming Top-$K$ filtering, and $K$-way sorted stream merging.
- Execute and analyze the two-phase in-place **Heap Sort** algorithm ($O(n \log n)$ worst-case time, $O(1)$ auxiliary space) and contrast it with Merge Sort and Quick Sort.
- Design real-time quantitative finance and e-commerce analytics pipelines, including anomalous transaction monitors, continuous two-heap streaming medians, and price-time priority limit order books.

---

### 1.2. Why FIFO Queues Are Insufficient

A standard **Queue** enforces a strict **First-In, First-Out (FIFO)** discipline: elements are processed solely in chronological order of arrival. While fair for homogeneous requests, FIFO breaks down whenever tasks carry different levels of urgency, cost, or economic value:

1. **Operating System CPU Scheduling:** Critical kernel interrupt handlers and real-time audio/video threads must preempt background batch jobs regardless of when they entered the ready queue.
2. **Hospital Emergency Triage:** A patient arriving with cardiac arrest (Priority 1) must be treated immediately ahead of patients waiting earlier with minor sprains (Priority 5).
3. **Graph Optimization Algorithms:** Dijkstra's shortest-path algorithm, Prim's minimum spanning tree algorithm, and $A^*$ heuristic search repeatedly extract the frontier vertex with the *minimum* tentative distance or estimated cost.
4. **Stock Exchange Limit Order Matching:** Modern electronic exchanges match orders by **Price-Time Priority**—the highest bid price (Max-Heap) and lowest ask price (Min-Heap) execute first; chronological arrival only breaks ties among identical prices.

---

### 1.3. The Priority Queue ADT

A **Priority Queue** is an abstract data type storing a dynamic collection of prioritized elements $(k, v)$, where $k$ is an orderable **key** (priority) and $v$ is the associated **payload** (item). Depending on convention, either the smallest key (**Min-Priority Queue**) or the largest key (**Max-Priority Queue**) has highest priority.

#### Core ADT Operations (Min-Priority Queue Convention)

| Operation | Description | Return Value |
| :--- | :--- | :--- |
| `insert(priority, item)` | Insert `item` associated with key `priority` into the priority queue. | `None` |
| `peek()` | Inspect the element with the minimum priority key without removing it. | `(priority, item)` |
| `extract_min()` | Remove and return the element with the minimum priority key. (`extract_max()` for Max-PQ). | `(priority, item)` |
| `change_priority(item, new_p)` | Update the priority key of an existing `item` and restore priority order. | `None` |
| `is_empty()` | Check whether the priority queue contains zero elements. | `bool` |
| `len()` | Return the current number of elements $n$ stored in the priority queue. | `int` |

---

### 1.4. Comparing Naive vs. Tree-Based Implementations

Before introducing Binary Heaps, let us evaluate how classic linear and tree data structures perform when implementing a Priority Queue of size $n$:

| Implementation Strategy | `insert()` | `peek()` | `extract_min()` | `build` ($n$ items) | Auxiliary Space / Overhead |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Unsorted Array / List** | $O(1)$ amortized | $O(n)$ | $O(n)$ | $O(n)$ | $O(1)$ pointers; poor extraction |
| **Sorted Array / List** (descending) | $O(n)$ | $O(1)$ | $O(1)$ | $O(n \log n)$ | $O(1)$ pointers; costly shifts on insert |
| **Sorted Linked List** | $O(n)$ | $O(1)$ | $O(1)$ | $O(n^2)$ | $O(n)$ pointer overhead; poor cache locality |
| **Balanced BST (AVL / Red-Black)** | $O(\log n)$ | $O(\log n)$ or $O(1)^*$ | $O(\log n)$ | $O(n \log n)$ | High memory overhead (2–3 pointers + metadata/node) |
| **Binary Heap (Array-Backed)** | **$O(\log n)$** | **$O(1)$** | **$O(\log n)$** | **$O(n)$** | **Zero pointers; contiguous array; best cache locality** |

*\*Note: A balanced BST achieves $O(1)$ `peek()` only if an explicit pointer to the minimum node is maintained upon every update.*

**Key Insight:** An unsorted list makes insertion fast ($O(1)$) but extraction slow ($O(n)$); a sorted list makes extraction fast ($O(1)$) but insertion slow ($O(n)$). A Balanced BST supports a total ordering (predecessor, successor, range queries), which is *overkill* when we only ever query the extremum. A **Binary Heap** relaxes total ordering into a *partial ordering*, achieving $O(1)$ `peek()`, $O(\log n)$ updates, linear $O(n)$ bulk construction, and zero pointer overhead.

---

## 2. Binary Heap Fundamentals

A **Binary Heap** is a binary tree that simultaneously satisfies two fundamental invariants: the **Structural Property** and the **Heap-Order Property**.

### 2.1. Invariant 1: Structural Property (Complete Binary Tree)

A binary heap must be a **Complete Binary Tree**:
1. Every level $0, 1, \dots, h - 1$ is completely filled with $2^d$ nodes at depth $d$.
2. The bottom level $h$ is filled strictly **from left to right** with no gaps.

Because a complete binary tree of height $h$ contains between $2^h$ and $2^{h+1} - 1$ nodes:

$$2^h \le n \le 2^{h+1} - 1 \implies h \le \log_2 n < h + 1 \implies h = \lfloor \log_2 n \rfloor$$

Consequently, the height of a binary heap with $n$ elements is strictly bounded by $\lfloor \log_2 n \rfloor = \Theta(\log n)$. Path-following operations from root to leaf or leaf to root never degenerate to $O(n)$ as in an unbalanced BST.

---

### 2.2. Invariant 2: Heap-Order Property (Min-Heap vs. Max-Heap)

- **Min-Heap Property:** For every node $i$ other than the root, the key stored at its parent is less than or equal to the key at node $i$:
  $$A[\text{parent}(i)] \le A[i]$$
  By transitivity, the **minimum** element always resides at the root $A[0]$.

- **Max-Heap Property:** For every node $i$ other than the root, the key stored at its parent is greater than or equal to the key at node $i$:
  $$A[\text{parent}(i)] \ge A[i]$$
  By transitivity, the **maximum** element always resides at the root $A[0]$.

> **Crucial Distinction (Heap vs. BST):** In a Binary Heap, there is **no ordering constraint between left and right siblings** or across cousins in different subtrees. In a Min-Heap, the left child can be larger or smaller than the right child, and a node at depth 3 in the left subtree can be smaller than a node at depth 1 in the right subtree. Searching for an arbitrary value in a heap therefore takes $O(n)$ time in the worst case.

---

### 2.3. Compact Array Representation (0-Based Indexing)

Because a complete binary tree has **no structural holes** when traversed in level-order (breadth-first), we can store all $n$ nodes sequentially inside a 0-indexed contiguous array `A[0 .. n-1]` without allocating node objects or `left`/`right`/`parent` pointers.

#### Index Arithmetic Formulas (0-Based)

For any node at index $i \in \{0, 1, \dots, n - 1\}$:
- **Root index:** $0$
- **Parent index:** $\text{parent}(i) = \lfloor (i - 1) / 2 \rfloor =$ `(i - 1) // 2` (for $i > 0$)
- **Left child index:** $\text{left}(i) = 2i + 1$ (exists iff $2i + 1 < n$)
- **Right child index:** $\text{right}(i) = 2i + 2$ (exists iff $2i + 2 < n$)
- **Internal (non-leaf) nodes:** indices $0$ through $\lfloor n / 2 \rfloor - 1$ (`(n // 2) - 1`)
- **Leaf nodes:** indices $\lfloor n / 2 \rfloor$ (`n // 2`) through $n - 1$

*(Proof of leaf boundary: Node $i$ is a leaf iff it has no left child, i.e., $2i + 1 \ge n \iff 2i \ge n - 1 \iff i \ge \lfloor n / 2 \rfloor$.)*

#### ASCII Tree-to-Array Mapping (Min-Heap of $n = 10$ elements)

```text
                  Logical Complete Binary Tree (Min-Heap)

                              [0] 10
                            /        \
                     [1] 15            [2] 20
                    /      \          /      \
               [3] 30     [4] 40  [5] 25     [6] 50
              /      \    /
          [7] 60  [8] 70 [9] 45

  Physical Array Representation (Level-Order Traversal):
  +-------+----+----+----+----+----+----+----+----+----+----+
  | Index |  0 |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 |
  +-------+----+----+----+----+----+----+----+----+----+----+
  | Value | 10 | 15 | 20 | 30 | 40 | 25 | 50 | 60 | 70 | 45 |
  +-------+----+----+----+----+----+----+----+----+----+----+
            |<------ Internal Nodes ----->|<---- Leaves --->|
                    0 .. (10//2 - 1 = 4)     5 .. 9
```

Let us verify index navigation for node `i = 3` (value `30`):
- `parent(3) = (3 - 1) // 2 = 1` $\rightarrow$ `A[1] = 15` ($15 \le 30$, valid!)
- `left(3)   = 2*3 + 1 = 7` $\rightarrow$ `A[7] = 60` ($30 \le 60$, valid!)
- `right(3)  = 2*3 + 2 = 8` $\rightarrow$ `A[8] = 70` ($30 \le 70$, valid!)

#### Hardware & Systems Advantages
1. **Zero Pointer Overhead:** Eliminates three 64-bit references (`parent`, `left`, `right` = 24 bytes per node) and per-node Python object allocation headers.
2. **Superior CPU Cache Locality:** Adjacent array slots occupy contiguous cache lines (typically 64 bytes), dramatically reducing L1/L2/L3 cache misses and TLB misses compared to pointer-chasing in linked trees.

---

## 3. Core Heap Operations & Step-by-Step Traces

All mutating operations on a Binary Heap follow the same paradigm: **preserve the Complete Binary Tree shape first, then restore the Heap-Order Property via local swaps along a single root-to-leaf path.**

### 3.1. Insertion & Up-Heap Bubbling (`_sift_up` / `heappush`)

To insert a new key $x$ into a Min-Heap of size $n$:
1. **Append at the next available leaf:** Place $x$ at index $i = n$ (`A.append(x)`), preserving completeness.
2. **Sift Up (Percolate Up / Up-Heap Bubbling):** While $i > 0$ and `A[i] < A[parent(i)]`, swap `A[i]` with `A[parent(i)]` and set $i \leftarrow \text{parent}(i)$.

#### Step-by-Step ASCII Trace: Insert `12` into `[10, 15, 20, 30, 40, 25, 50]`

```text
Step 1: Append 12 at index i = 7 (left child of index 3, value 30)
            10                            Array: [10, 15, 20, 30, 40, 25, 50, 12]
          /    \                          Violation: A[7]=12 < A[parent(7)=3]=30
        15      20
       /  \    /  \
     30   40  25  50
    /
  [12]  <-- i = 7

Step 2: Swap A[7]=12 with A[3]=30; move i = 3
            10                            Array: [10, 15, 20, 12, 40, 25, 50, 30]
          /    \                          Violation: A[3]=12 < A[parent(3)=1]=15
        15      20
       /  \    /  \
    [12]  40  25  50
    /
   30

Step 3: Swap A[3]=12 with A[1]=15; move i = 1
            10                            Array: [10, 12, 20, 15, 40, 25, 50, 30]
          /    \                          Check parent(1)=0: A[1]=12 >= A[0]=10
       [12]     20                        Heap-Order restored! Terminate.
       /  \    /  \
     15   40  25  50
    /
   30
```

- **Time Complexity:** At each iteration, $i$ moves up one tree level. Since tree height is $\lfloor \log_2 n \rfloor$, `_sift_up` performs at most $\lfloor \log_2 n \rfloor$ comparisons and swaps $\implies O(\log n)$ worst-case time (and $O(1)$ average time for random insertions, since half the nodes are leaves!).

---

### 3.2. Extracting Extremum & Down-Heap Bubbling (`_sift_down` / `heappop`)

To extract the minimum element from a non-empty Min-Heap:
1. **Save the root:** Store `min_val = A[0]`.
2. **Move last leaf to root:** Pop the rightmost leaf `last = A.pop()` and overwrite `A[0] = last` (if the heap is still non-empty). Completeness is immediately preserved!
3. **Sift Down (Percolate Down / Down-Heap Bubbling):** Starting at $i = 0$, compare `A[i]` with its existing children. If `A[i]` is strictly greater than its **smallest child** $c_{\min}$, swap `A[i]` with `A[c_min]` and set $i \leftarrow c_{\min}$. Repeat until $i$ is a leaf or `A[i] <= A[c_min]`.

> **Why swap with the *smaller* child in a Min-Heap?** If a node has children `15` and `20`, swapping with `20` would promote `20` above `15`, creating a *new* heap-order violation ($20 > 15$)! Promoting the smaller child `15` guarantees $15 \le 20$.

#### Step-by-Step ASCII Trace: `extract_min()` on `[10, 12, 20, 15, 40, 25, 50, 30]`

```text
Step 1: Save root (10). Move last element A[7]=30 to root A[0]; shrink size to 7.
           [30]                           Array: [30, 12, 20, 15, 40, 25, 50]
          /    \                          Children of i=0: left=12 (idx 1), right=20 (idx 2)
        12      20                        Smallest child is A[1]=12. Since 30 > 12, swap!
       /  \    /  \
     15   40  25  50

Step 2: Swap A[0]=30 with A[1]=12; move i = 1
            12                            Array: [12, 30, 20, 15, 40, 25, 50]
          /    \                          Children of i=1: left=15 (idx 3), right=40 (idx 4)
       [30]     20                        Smallest child is A[3]=15. Since 30 > 15, swap!
       /  \    /  \
     15   40  25  50

Step 3: Swap A[1]=30 with A[3]=15; move i = 3
            12                            Array: [12, 15, 20, 30, 40, 25, 50]
          /    \                          Index i=3 has left=2*3+1=7 >= n (7) -> i=3 is a leaf.
        15      20                        Heap-Order restored! Return extracted root = 10.
       /  \    /  \
    [30]  40  25  50
```

- **Time Complexity:** At each level, `_sift_down` performs at most 2 comparisons (finding the smaller child and comparing with `A[i]`) and 1 swap. Across at most $h = \lfloor \log_2 n \rfloor$ levels, total work is $\le 2 \lfloor \log_2 n \rfloor$ comparisons $\implies O(\log n)$ worst-case time.

---

### 3.3. Updating Priority & Indexed Priority Queues (`decrease_key` / `increase_key`)

In graph algorithms like Dijkstra's shortest paths or Prim's MST, discovering a shorter edge relaxes a vertex's tentative distance, requiring `change_priority(item, new_priority)`:
- **Bottleneck in a plain binary heap:** Finding where `item` currently sits inside `A` requires a linear scan ($O(n)$), destroying the $O(\log n)$ advantage.
- **Solution 1 — Indexed Priority Queue (`IndexedMinPQ`):** Maintain an auxiliary hash map `pos: dict[Item, int]` mapping each unique `item` to its current array index `i`. Every swap in `_sift_up` and `_sift_down` updates `pos` in $O(1)$ time!
  - If `new_priority < old_priority` (`decrease_key` in Min-Heap): call `_sift_up(i)` in $O(\log n)$.
  - If `new_priority > old_priority` (`increase_key` in Min-Heap): call `_sift_down(i)` in $O(\log n)$.
- **Solution 2 — Lazy Deletion Pattern (Standard Library Idiom):** Push a fresh tuple `(new_priority, item)` onto the heap and record the latest valid priority in a dictionary `best_p[item] = new_priority`. Whenever an outdated entry is popped (`priority != best_p[item]`), simply discard and skip it.

---

## 4. Building a Heap in Linear Time — Floyd's Bottom-Up `heapify` ($O(n)$)

Given an arbitrary unsorted array `A` of $n$ elements, how quickly can we transform `A` in-place into a valid Binary Heap?

### 4.1. Naive Top-Down Construction vs. Floyd's Bottom-Up Construction

1. **Top-Down Approach ($n$ repeated `insert`s):** Start with an empty heap and insert elements $i = 0, 1, \dots, n - 1$ using `_sift_up(i)`. Because the bottom half of the tree ($n / 2$ leaves) lives at depth $\approx \log_2 n$, inserting small keys near the end forces $O(n)$ elements to travel $O(\log n)$ levels upward, resulting in $\Theta(n \log n)$ worst-case time.
2. **Floyd's Bottom-Up Approach (Robert W. Floyd, 1964):**
   - All elements at indices $\lfloor n / 2 \rfloor \dots n - 1$ are **leaves**—each leaf is trivially a valid 1-node heap!
   - Iterate **backward** over all internal nodes from $i = \lfloor n / 2 \rfloor - 1$ down to $0$, invoking `_sift_down(i)` at each node.
   - **Loop Invariant:** Prior to executing `_sift_down(i)`, both subtrees rooted at `left(i)` and `right(i)` (which have larger indices $> i$) are already valid heaps. Thus, a single `_sift_down(i)` merges node $i$ with its two heapified subtrees into a valid heap rooted at $i$.

#### Trace of Bottom-Up Min-Heap `heapify` on `A = [50, 30, 20, 15, 10, 8, 16]` ($n = 7$)

Leaves are indices `7 // 2 = 3` through `6` (`[15, 10, 8, 16]`). Internal nodes are `i = 2, 1, 0`:
- **`i = 2` (`A[2] = 20`):** Children `A[5] = 8`, `A[6] = 16`. Smallest child is `8` (idx 5). Swap `20` $\leftrightarrow$ `8` $\rightarrow$ `[50, 30, 8, 15, 10, 20, 16]`.
- **`i = 1` (`A[1] = 30`):** Children `A[3] = 15`, `A[4] = 10`. Smallest child is `10` (idx 4). Swap `30` $\leftrightarrow$ `10` $\rightarrow$ `[50, 10, 8, 15, 30, 20, 16]`.
- **`i = 0` (`A[0] = 50`):** Children `A[1] = 10`, `A[2] = 8`. Smallest child is `8` (idx 2). Swap `50` $\leftrightarrow$ `8`; now at `i = 2`, children are `A[5] = 20`, `A[6] = 16`, smallest is `16` (idx 6). Swap `50` $\leftrightarrow$ `16` $\rightarrow$ **`[8, 10, 16, 15, 30, 20, 50]`** (Valid Min-Heap in just 4 swaps!).

---

### 4.2. Rigorous Mathematical Proof of $O(n)$ Time Complexity

Why does calling an $O(\log n)$ procedure (`_sift_down`) roughly $n / 2$ times take **$O(n)$** total time rather than $O(n \log n)$? Because **most nodes in a complete binary tree sit near the bottom**, where their height $h$ (maximum downward travel distance) is tiny!

- Half of all nodes ($\approx n/2$) are leaves at height $h = 0$ $\rightarrow$ $0$ swaps.
- A quarter of all nodes ($\approx n/4$) are at height $h = 1$ $\rightarrow$ at most $1$ swap each.
- An eighth of all nodes ($\approx n/8$) are at height $h = 2$ $\rightarrow$ at most $2$ swaps each.
- Only $1$ node (the root) is at maximum height $h = \lfloor \log_2 n \rfloor$.

#### Formal Derivation

**Lemma:** In any $n$-element binary heap, there are at most $\left\lceil \dfrac{n}{2^{h+1}} \right\rceil$ nodes of height $h$ (where height $h$ is the longest path from that node down to a leaf).

Since executing `_sift_down` on a node of height $h$ costs $O(h) \le c \cdot h$ work for some constant $c > 0$, the total running time $T(n)$ of `build_heap` is bounded by:

$$T(n) \le \sum_{h=0}^{\lfloor \log_2 n \rfloor} \left\lceil \frac{n}{2^{h+1}} \right\rceil \cdot c \cdot h$$

Note that for $h \le \lfloor \log_2 n \rfloor$, we have $\frac{n}{2^{h+1}} \ge \frac{1}{2}$, so $\left\lceil \frac{n}{2^{h+1}} \right\rceil \le \frac{n}{2^{h+1}} + 1 \le \frac{n}{2^h}$ (using $2^h \le n$). Substituting this clean upper bound and extending the upper limit to $\infty$:

$$T(n) \le \sum_{h=0}^{\lfloor \log_2 n \rfloor} \left(\frac{n}{2^h}\right) c \cdot h = c \cdot n \sum_{h=0}^{\lfloor \log_2 n \rfloor} \frac{h}{2^h} \le c \cdot n \sum_{h=0}^{\infty} \frac{h}{2^h}$$

Let us evaluate the convergent infinite series $S = \sum_{h=0}^{\infty} \frac{h}{2^h}$ explicitly. Recall the geometric series $\sum_{h=0}^{\infty} x^h = \frac{1}{1 - x}$ for $|x| < 1$. Differentiating both sides with respect to $x$ and multiplying by $x$:

$$\sum_{h=1}^{\infty} h x^{h-1} = \frac{1}{(1 - x)^2} \implies \sum_{h=0}^{\infty} h x^h = \frac{x}{(1 - x)^2}$$

Substituting $x = \frac{1}{2}$:

$$S = \sum_{h=0}^{\infty} \frac{h}{2^h} = \frac{1/2}{(1 - 1/2)^2} = \frac{1/2}{1/4} = 2$$

*(Equivalently, without calculus: $S - \frac{1}{2}S = \sum_{h=1}^{\infty} \frac{1}{2^h} = 1 \implies \frac{1}{2}S = 1 \implies S = 2$.)*

Substituting $S = 2$ back into our bound for $T(n)$:

$$T(n) \le c \cdot n \cdot 2 = 2cn = O(n)$$

Since the algorithm must inspect every internal node at least once ($\Omega(n)$), Floyd's bottom-up `heapify` runs in tight **$\Theta(n)$** linear time! $\blacksquare$

---

## 5. From-Scratch Python Implementation & Standard Library `heapq`

### 5.1. Complete Object-Oriented `MinHeap`, `MaxHeap`, and `IndexedMinPQ` From Scratch

Below is a clean, production-grade implementation of `MinHeap`, `MaxHeap`, and an `IndexedMinPQ` supporting $O(\log n)$ priority updates.

```python
from typing import Any, Generic, Iterable, Optional, TypeVar

T = TypeVar("T")


class MinHeap(Generic[T]):
    """Array-backed Binary Min-Heap implemented from scratch."""

    def __init__(self, items: Optional[Iterable[T]] = None) -> None:
        self._data: list[T] = list(items) if items is not None else []
        if self._data:
            self.build_heap()

    def __len__(self) -> int:
        return len(self._data)

    def is_empty(self) -> bool:
        return len(self._data) == 0

    def peek(self) -> T:
        if self.is_empty():
            raise IndexError("peek from an empty MinHeap")
        return self._data[0]

    def push(self, item: T) -> None:
        """Insert item into the heap in O(log n) worst-case time."""
        self._data.append(item)
        self._sift_up(len(self._data) - 1)

    def pop(self) -> T:
        """Remove and return the smallest item in O(log n) worst-case time."""
        if self.is_empty():
            raise IndexError("pop from an empty MinHeap")
        min_item = self._data[0]
        last_item = self._data.pop()
        if self._data:
            self._data[0] = last_item
            self._sift_down(0)
        return min_item

    def build_heap(self) -> None:
        """Floyd's bottom-up heap construction in O(n) linear time."""
        n = len(self._data)
        for i in range((n // 2) - 1, -1, -1):
            self._sift_down(i)

    def _sift_up(self, idx: int) -> None:
        while idx > 0:
            parent = (idx - 1) // 2
            if self._data[idx] < self._data[parent]:
                self._data[idx], self._data[parent] = self._data[parent], self._data[idx]
                idx = parent
            else:
                break

    def _sift_down(self, idx: int) -> None:
        n = len(self._data)
        while True:
            smallest = idx
            left = 2 * idx + 1
            right = 2 * idx + 2

            if left < n and self._data[left] < self._data[smallest]:
                smallest = left
            if right < n and self._data[right] < self._data[smallest]:
                smallest = right

            if smallest != idx:
                self._data[idx], self._data[smallest] = self._data[smallest], self._data[idx]
                idx = smallest
            else:
                break


class MaxHeap(Generic[T]):
    """Array-backed Binary Max-Heap implemented from scratch."""

    def __init__(self, items: Optional[Iterable[T]] = None) -> None:
        self._data: list[T] = list(items) if items is not None else []
        if self._data:
            self.build_heap()

    def __len__(self) -> int:
        return len(self._data)

    def is_empty(self) -> bool:
        return len(self._data) == 0

    def peek(self) -> T:
        if self.is_empty():
            raise IndexError("peek from an empty MaxHeap")
        return self._data[0]

    def push(self, item: T) -> None:
        self._data.append(item)
        self._sift_up(len(self._data) - 1)

    def pop(self) -> T:
        if self.is_empty():
            raise IndexError("pop from an empty MaxHeap")
        max_item = self._data[0]
        last_item = self._data.pop()
        if self._data:
            self._data[0] = last_item
            self._sift_down(0)
        return max_item

    def build_heap(self) -> None:
        n = len(self._data)
        for i in range((n // 2) - 1, -1, -1):
            self._sift_down(i)

    def _sift_up(self, idx: int) -> None:
        while idx > 0:
            parent = (idx - 1) // 2
            if self._data[idx] > self._data[parent]:
                self._data[idx], self._data[parent] = self._data[parent], self._data[idx]
                idx = parent
            else:
                break

    def _sift_down(self, idx: int) -> None:
        n = len(self._data)
        while True:
            largest = idx
            left = 2 * idx + 1
            right = 2 * idx + 2

            if left < n and self._data[left] > self._data[largest]:
                largest = left
            if right < n and self._data[right] > self._data[largest]:
                largest = right

            if largest != idx:
                self._data[idx], self._data[largest] = self._data[largest], self._data[idx]
                idx = largest
            else:
                break


class IndexedMinPQ:
    """Indexed Min-Priority Queue supporting O(log n) change_priority."""

    def __init__(self) -> None:
        self._heap: list[tuple[float, Any]] = []
        self._pos: dict[Any, int] = {}

    def __len__(self) -> int:
        return len(self._heap)

    def __contains__(self, key: Any) -> bool:
        return key in self._pos

    def insert(self, key: Any, priority: float) -> None:
        if key in self._pos:
            self.change_priority(key, priority)
            return
        idx = len(self._heap)
        self._heap.append((priority, key))
        self._pos[key] = idx
        self._sift_up(idx)

    def extract_min(self) -> tuple[Any, float]:
        if not self._heap:
            raise IndexError("extract_min from an empty IndexedMinPQ")
        min_priority, min_key = self._heap[0]
        last_entry = self._heap.pop()
        del self._pos[min_key]
        if self._heap:
            self._heap[0] = last_entry
            self._pos[last_entry[1]] = 0
            self._sift_down(0)
        return min_key, min_priority

    def change_priority(self, key: Any, new_priority: float) -> None:
        if key not in self._pos:
            raise KeyError(f"Key {key!r} not found in priority queue")
        idx = self._pos[key]
        old_priority, _ = self._heap[idx]
        self._heap[idx] = (new_priority, key)
        if new_priority < old_priority:
            self._sift_up(idx)
        elif new_priority > old_priority:
            self._sift_down(idx)

    def _swap(self, i: int, j: int) -> None:
        self._heap[i], self._heap[j] = self._heap[j], self._heap[i]
        self._pos[self._heap[i][1]] = i
        self._pos[self._heap[j][1]] = j

    def _sift_up(self, idx: int) -> None:
        while idx > 0:
            parent = (idx - 1) // 2
            if self._heap[idx][0] < self._heap[parent][0]:
                self._swap(idx, parent)
                idx = parent
            else:
                break

    def _sift_down(self, idx: int) -> None:
        n = len(self._heap)
        while True:
            smallest = idx
            left, right = 2 * idx + 1, 2 * idx + 2
            if left < n and self._heap[left][0] < self._heap[smallest][0]:
                smallest = left
            if right < n and self._heap[right][0] < self._heap[smallest][0]:
                smallest = right
            if smallest != idx:
                self._swap(idx, smallest)
                idx = smallest
            else:
                break
```

---

### 5.2. Practical Guide to Python's Built-in `heapq` Module

Python's standard library provides the `heapq` module (implemented in C under `_heapq` for high throughput). Rather than wrapping a list in a custom class, `heapq` operates **directly on a standard Python `list` as a 0-indexed Min-Heap**.

#### Core `heapq` Functions

| Function | Time Complexity | Semantics & Optimization Benefit |
| :--- | :---: | :--- |
| `heapq.heapify(x)` | $O(n)$ | Transforms list `x` into a Min-Heap in-place via Floyd's bottom-up algorithm. |
| `heapq.heappush(h, item)` | $O(\log n)$ | Appends `item` to `h` and sifts up. |
| `heapq.heappop(h)` | $O(\log n)$ | Pops and returns `h[0]` (smallest item); raises `IndexError` if empty. |
| `h[0]` | $O(1)$ | Peeks at the minimum element without mutating `h`. |
| `heapq.heappushpop(h, item)` | $O(\log n)$ | **Push then pop** in one step. If `item <= h[0]`, returns `item` immediately in $O(1)$! Ideal for Top-$K$. |
| `heapq.heapreplace(h, item)` | $O(\log n)$ | **Pop then push** in one step (`old = h[0]; h[0] = item; sift_down(0)`). Faster than separate `pop` + `push`. |
| `heapq.nsmallest(k, iter)` / `nlargest(k, iter)` | $O(n \log k)$ | Returns the $k$ smallest/largest items efficiently when $k \ll n$. |

#### Pitfall 1: Safe Tie-Breaking with `(priority, tie_breaker, item)`

Python compares tuples **lexicographically**: `(p1, item1) < (p2, item2)` first compares `p1 < p2`. However, **when `p1 == p2`, Python attempts to compare `item1 < item2`!** If `item` is a `dict` or a custom class without `__lt__`, Python raises `TypeError: '<' not supported between instances of 'dict' and 'dict'`.

**Canonical Fix:** Insert a strictly increasing integer `count` from `itertools.count()` as the second element: `(priority, next(counter), item)`. Because two counts are never equal, Python **never** compares `item`, and equal-priority tasks automatically preserve FIFO arrival stability!

#### Pitfall 2: Simulating a Max-Heap Cleanly in `heapq`

Because `heapq` only implements a **Min-Heap**, we use one of two clean patterns for a Max-Heap:
1. **Numeric Negation:** For numeric priorities `p`, store `(-p, next(counter), item)` and negate `-neg_p` upon extraction.
2. **Order-Inverting Wrapper Class:** For arbitrary comparable keys (such as strings or timestamps where `-key` is invalid), wrap items in a lightweight `@total_ordering` class whose `__lt__` reverses `<` into `>`.

```python
from functools import total_ordering
import heapq
import itertools


@total_ordering
class ReverseOrder:
    """Wraps any comparable object so heapq behaves as a Max-Heap."""

    __slots__ = ("val",)

    def __init__(self, val):
        self.val = val

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, ReverseOrder):
            return NotImplemented
        return self.val == other.val

    def __lt__(self, other: "ReverseOrder") -> bool:
        return self.val > other.val  # Inverted comparison!


# Demonstration: Tie-breaking with dicts + Max-Heap simulation
counter = itertools.count()
task_pq: list[tuple[int, int, dict]] = []

heapq.heappush(task_pq, (1, next(counter), {"job": "Alert-A"}))
heapq.heappush(task_pq, (1, next(counter), {"job": "Alert-B"}))  # Tie in priority!
heapq.heappush(task_pq, (0, next(counter), {"job": "Kernel-Panic"}))

first = heapq.heappop(task_pq)[2]["job"]   # "Kernel-Panic" (priority 0)
second = heapq.heappop(task_pq)[2]["job"]  # "Alert-A" (FIFO tie-break!)

# Max-Heap over strings using ReverseOrder
word_max_heap: list[ReverseOrder] = []
for w in ["delta", "alpha", "omega", "beta"]:
    heapq.heappush(word_max_heap, ReverseOrder(w))
largest_word = heapq.heappop(word_max_heap).val  # "omega"
```

---

### 5.3. Classic Algorithmic Patterns: Streaming Top-$K$ & Merging $K$ Sorted Streams

#### Pattern 1: Streaming Top-$K$ Largest Elements in $O(n \log k)$ Time and $O(k)$ Space

Suppose an unbounded stream produces $n = 10^9$ records and we want the $k = 10$ **largest** items. Sorting the entire stream requires $O(n \log n)$ time and $O(n)$ RAM (impossible if $n$ exceeds memory). Using a Max-Heap of size $n$ still wastes $O(n)$ RAM.

**Optimal Strategy:** Maintain a **Min-Heap of fixed capacity $k$** storing the $k$ largest elements seen so far!
- The root `heap[0]` is the **smallest among the current Top-$K$** (the *gatekeeper threshold*).
- When a new element `x` arrives:
  - If `len(heap) < k`, push `x`.
  - Else if `x > heap[0]`, evict `heap[0]` and insert `x` in one step via `heapq.heappushpop(heap, x)` ($O(\log k)$).
  - Else (`x <= heap[0]`), ignore `x` in **$O(1)$** time!

#### Pattern 2: Merging $K$ Sorted Streams in $O(N \log K)$ Time and $O(K)$ Space

Given $K$ sorted log files or database shards containing $N$ total records, we push the initial head element `(value, stream_idx, iterator)` from each non-empty stream into a Min-Heap of size at most $K$. Repeatedly popping the global minimum and pushing the next item from that same iterator produces a globally sorted stream in $O(N \log K)$ time and $O(K)$ memory.

```python
import heapq
from typing import Iterable, Iterator, TypeVar

T = TypeVar("T")


def streaming_top_k(stream: Iterable[T], k: int) -> list[T]:
    """Return the k largest items from a stream in O(n log k) time and O(k) space."""
    if k <= 0:
        return []
    min_heap: list[T] = []
    for item in stream:
        if len(min_heap) < k:
            heapq.heappush(min_heap, item)
        elif item > min_heap[0]:
            heapq.heapreplace(min_heap, item)
    return sorted(min_heap, reverse=True)


def merge_k_sorted_streams(streams: list[Iterable[T]]) -> Iterator[T]:
    """Yield all N items across K sorted streams in O(N log K) time and O(K) space."""
    min_heap: list[tuple[T, int, Iterator[T]]] = []
    for stream_id, stream in enumerate(streams):
        it = iter(stream)
        first = next(it, None)
        if first is not None:
            heapq.heappush(min_heap, (first, stream_id, it))

    while min_heap:
        val, stream_id, it = heapq.heappop(min_heap)
        yield val
        nxt = next(it, None)
        if nxt is not None:
            heapq.heappush(min_heap, (nxt, stream_id, it))
```

---

## 6. The Heap Sort Algorithm

### 6.1. Two-Phase In-Place Heap Sort

Invented by J. W. J. Williams (1964) and refined into an in-place algorithm by R. W. Floyd (1964), **Heap Sort** sorts an array `arr` of $n$ elements **in ascending order** without allocating any auxiliary array ($O(1)$ extra space).

> **Why use a Max-Heap (not a Min-Heap) for ascending sort?**  
> In a Max-Heap, the maximum element sits at `arr[0]`. When we extract it, slot `arr[n - 1]` at the back of the heap becomes vacated—which is **precisely the final sorted position** of the maximum element! Partitioning the array into an active Max-Heap prefix `arr[0 .. end]` and a sorted suffix `arr[end + 1 .. n - 1]` achieves true $O(1)$-space in-place sorting.

#### The Two Phases
- **Phase 1 — Build Max-Heap ($O(n)$):** Run Floyd's bottom-up `_sift_down` from `i = (n // 2) - 1` down to `0`.
- **Phase 2 — Repeated Extraction ($O(n \log n)$):** For `end` from `n - 1` down to `1`:
  1. Swap `arr[0]` (largest remaining element) with `arr[end]`.
  2. Restore the Max-Heap property on the reduced prefix `arr[0 .. end - 1]` via `_sift_down(arr, 0, end)`.

```python
def _sift_down_max(arr: list, start: int, end: int) -> None:
    """Sift down node `start` within Max-Heap slice arr[0 .. end - 1]."""
    root = start
    while True:
        largest = root
        left = 2 * root + 1
        right = 2 * root + 2

        if left < end and arr[left] > arr[largest]:
            largest = left
        if right < end and arr[right] > arr[largest]:
            largest = right

        if largest != root:
            arr[root], arr[largest] = arr[largest], arr[root]
            root = largest
        else:
            break


def heap_sort(arr: list) -> list:
    """In-place Heap Sort in O(n log n) worst-case time and O(1) auxiliary space."""
    n = len(arr)
    # Phase 1: Build Max-Heap in O(n) time
    for i in range((n // 2) - 1, -1, -1):
        _sift_down_max(arr, i, n)

    # Phase 2: Extract elements one by one in O(n log n) time
    for end in range(n - 1, 0, -1):
        arr[0], arr[end] = arr[end], arr[0]  # Move current max to its final slot
        _sift_down_max(arr, 0, end)          # Restore Max-Heap on prefix [0..end-1]
    return arr
```

---

### 6.2. Complete Step-by-Step Array Trace of Heap Sort

Let us trace `heap_sort` on `arr = [4, 10, 3, 5, 1]` ($n = 5$):

```text
Initial Unsorted Array:  [4, 10, 3, 5, 1]

--- PHASE 1: Build Max-Heap (internal nodes i = 1 down to 0) ---
  i = 1 (arr[1]=10): children arr[3]=5, arr[4]=1 -> 10 >= max(5, 1), no swap.
                     Array: [4, 10, 3, 5, 1]
  i = 0 (arr[0]=4) : children arr[1]=10, arr[2]=3 -> swap 4 <-> 10 (idx 1);
                     at idx 1, children arr[3]=5, arr[4]=1 -> swap 4 <-> 5 (idx 3).
                     Max-Heap Built: [10, 5, 3, 4, 1]

--- PHASE 2: Swap Root with End & Sift Down Prefix ---
  end = 4: Swap arr[0]=10 <-> arr[4]=1   -> [1, 5, 3, 4 | 10]
           Sift down arr[0]=1 in [0..3]  -> [5, 4, 3, 1 | 10]
  end = 3: Swap arr[0]=5  <-> arr[3]=1   -> [1, 4, 3 | 5, 10]
           Sift down arr[0]=1 in [0..2]  -> [4, 1, 3 | 5, 10] (children of idx 0 are 4 and 3; swap 1 <-> 4)
  end = 2: Swap arr[0]=4  <-> arr[2]=3   -> [3, 1 | 4, 5, 10]
           Sift down arr[0]=3 in [0..1]  -> [3, 1 | 4, 5, 10] (3 >= 1, already valid)
  end = 1: Swap arr[0]=3  <-> arr[1]=1   -> [1 | 3, 4, 5, 10]
           Prefix size is 1              -> Done!

Final Sorted Array:      [1, 3, 4, 5, 10]
```

---

### 6.3. Comparison: Heap Sort vs. Merge Sort vs. Quick Sort

| Criterion | **Heap Sort** | **Merge Sort** | **Quick Sort** (Randomized / Median-of-3) |
| :--- | :---: | :---: | :---: |
| **Best-Case Time** | $\Theta(n \log n)$ (or $O(n)$ all-equal) | $\Theta(n \log n)$ | $\Theta(n \log n)$ |
| **Average-Case Time** | $\Theta(n \log n)$ | $\Theta(n \log n)$ | $\Theta(n \log n)$ |
| **Worst-Case Time** | **$\Theta(n \log n)$** (Guaranteed!) | **$\Theta(n \log n)$** | $\Theta(n^2)$ |
| **Auxiliary Space** | **$O(1)$ (In-place)** | $O(n)$ | $O(\log n)$ recursion stack |
| **Stability** | **Unstable** | **Stable** | Unstable (in-place partitioning) |
| **CPU Cache Locality** | Moderate/Poor (index jumps $i \to 2i+1$) | Good (sequential scans) | **Excellent** (sequential scans) |

#### Proof of Heap Sort Instability (3-Element Counterexample)
Consider `[(2, 'A'), (2, 'B'), (1, 'C')]` sorted solely by numeric key:
1. Phase 1 already forms a valid Max-Heap `[2_A, 2_B, 1_C]`.
2. In Phase 2 (`end = 2`), `arr[0]` (`2_A`) swaps directly with `arr[2]` (`1_C`), placing **`2_A` at index 2 (after `2_B`)**: `[1_C, 2_B | 2_A]`. Sift-down produces `[2_B, 1_C | 2_A]`, and the final swap yields `[1_C, 2_B, 2_A]`. The original relative order `(2, 'A')` before `(2, 'B')` was reversed!

> **Systems Note (Introsort):** Although Quick Sort usually runs $1.5\times$–$2\times$ faster than Heap Sort in practice due to sequential cache locality, C++ `std::sort` (**Introsort**) automatically falls back to **Heap Sort** whenever Quick Sort's recursion depth exceeds $2 \lfloor \log_2 n \rfloor$, combining Quick Sort's practical speed with Heap Sort's ironclad $O(n \log n)$ worst-case guarantee and $O(1)$ space!

---

## 7. Practical Finance & E-Commerce Application

In quantitative finance and high-throughput e-commerce platforms, heaps power real-time streaming analytics where batch sorting is far too slow:

1. **Real-Time Top-$K$ Anomalous Financial Transactions Monitor:** Fraud engines evaluate thousands of card/wallet payments per second, assigning each transaction an anomaly risk score $s \in [0, 100]$. Maintaining a bounded **Min-Heap of size $K$** tracks the $K$ riskiest transactions continuously in $O(\log K)$ per event and $O(K)$ memory.
2. **Continuous Two-Heap Streaming Median & Limit Order Book Spread Tracker:**
   - **Two-Heap Median:** To track the exact rolling median of transaction amounts without re-sorting ($O(n \log n)$), we partition values into a **Max-Heap `lower`** (smaller half) and a **Min-Heap `upper`** (larger half) such that $0 \le |\text{lower}| - |\text{upper}| \le 1$. Insertion takes $O(\log n)$ and querying the exact median takes **$O(1)$**!
   - **Limit Order Book (Bid-Ask Spread & Price-Time Matching):** Buy orders (*Bids*) sit in a **Max-Heap** keyed by `(-price, timestamp)`, while sell orders (*Asks*) sit in a **Min-Heap** keyed by `(+price, timestamp)`. Whenever $\text{best\_bid} \ge \text{best\_ask}$, trades execute immediately; otherwise, the market **Bid-Ask Spread** ($\text{best\_ask} - \text{best\_bid}$) is queried in $O(1)$ time.

```python
from dataclasses import dataclass
import heapq
import itertools


@dataclass(frozen=True)
class Transaction:
    tx_id: str
    merchant: str
    amount_usd: float
    risk_score: float


class AnomalousTransactionMonitor:
    """Real-time Top-K anomalous transaction monitor using a bounded Min-Heap."""

    def __init__(self, k: int) -> None:
        if k <= 0:
            raise ValueError("k must be positive")
        self.k = k
        self._counter = itertools.count()
        self._min_heap: list[tuple[float, int, Transaction]] = []

    def ingest(self, tx: Transaction) -> None:
        entry = (tx.risk_score, next(self._counter), tx)
        if len(self._min_heap) < self.k:
            heapq.heappush(self._min_heap, entry)
        elif tx.risk_score > self._min_heap[0][0]:
            heapq.heapreplace(self._min_heap, entry)

    def top_alerts(self) -> list[Transaction]:
        return [
            entry[2]
            for entry in sorted(self._min_heap, key=lambda e: (-e[0], e[1]))
        ]


class StreamingMedianTracker:
    """Continuous exact median tracker in O(log n) update and O(1) query time."""

    def __init__(self) -> None:
        self._lower_max: list[float] = []  # Max-heap via negated floats
        self._upper_min: list[float] = []  # Standard Min-heap

    def add_value(self, x: float) -> None:
        # Step 1: Push to lower_max, then move largest of lower_max to upper_min
        largest_lower = -heapq.heappushpop(self._lower_max, -x)
        heapq.heappush(self._upper_min, largest_lower)

        # Step 2: Rebalance so len(lower_max) == len(upper_min) or +1
        if len(self._upper_min) > len(self._lower_max):
            smallest_upper = heapq.heappop(self._upper_min)
            heapq.heappush(self._lower_max, -smallest_upper)

    def median(self) -> float:
        if not self._lower_max:
            raise ValueError("No data ingested yet")
        if len(self._lower_max) > len(self._upper_min):
            return -self._lower_max[0]
        return (-self._lower_max[0] + self._upper_min[0]) / 2.0


class LimitOrderBook:
    """Price-time priority Limit Order Book tracking Bid-Ask Spread & Trades."""

    def __init__(self, symbol: str) -> None:
        self.symbol = symbol
        self._seq = itertools.count(1)
        self._bids: list[tuple[float, int, str, int]] = []  # (-price, seq, id, qty)
        self._asks: list[tuple[float, int, str, int]] = []  # (+price, seq, id, qty)

    def submit_order(self, side: str, order_id: str, price: float, qty: int) -> list[str]:
        trades: list[str] = []
        seq = next(self._seq)
        if side.upper() == "BUY":
            heapq.heappush(self._bids, (-price, seq, order_id, qty))
        elif side.upper() == "SELL":
            heapq.heappush(self._asks, (price, seq, order_id, qty))
        else:
            raise ValueError("side must be 'BUY' or 'SELL'")

        # Continuous matching loop while best_bid >= best_ask
        while self._bids and self._asks and (-self._bids[0][0] >= self._asks[0][0]):
            neg_bid_p, b_seq, b_id, b_qty = heapq.heappop(self._bids)
            ask_p, a_seq, a_id, a_qty = heapq.heappop(self._asks)
            matched_qty = min(b_qty, a_qty)
            exec_price = ask_p if a_seq < b_seq else -neg_bid_p
            trades.append(
                f"MATCH {matched_qty} {self.symbol} @ ${exec_price:.2f} ({b_id} <-> {a_id})"
            )
            if b_qty > matched_qty:
                heapq.heappush(self._bids, (neg_bid_p, b_seq, b_id, b_qty - matched_qty))
            if a_qty > matched_qty:
                heapq.heappush(self._asks, (ask_p, a_seq, a_id, a_qty - matched_qty))
        return trades

    def quote_spread(self) -> tuple[float | None, float | None, float | None]:
        best_bid = -self._bids[0][0] if self._bids else None
        best_ask = self._asks[0][0] if self._asks else None
        spread = round(best_ask - best_bid, 4) if (best_bid and best_ask) else None
        return best_bid, best_ask, spread


if __name__ == "__main__":
    # 1. Monitor Top-3 High-Risk E-Commerce Transactions & Rolling Median
    monitor = AnomalousTransactionMonitor(k=3)
    median_tracker = StreamingMedianTracker()
    sample_stream = [
        Transaction("TX-101", "ElectroMart", 120.0, 18.5),
        Transaction("TX-102", "LuxWatchGlobal", 4850.0, 94.2),
        Transaction("TX-103", "FreshGrocer", 45.0, 4.1),
        Transaction("TX-104", "CryptoGiftCards", 1990.0, 89.7),
        Transaction("TX-105", "CoffeeCorner", 8.5, 1.2),
        Transaction("TX-106", "OffshoreWireHub", 9200.0, 97.8),
    ]
    for tx in sample_stream:
        monitor.ingest(tx)
        median_tracker.add_value(tx.amount_usd)

    print("Top-3 Risk Alerts:", [(t.tx_id, t.risk_score) for t in monitor.top_alerts()])
    print(f"Streaming Median Transaction Amount: ${median_tracker.median():.2f}")

    # 2. Price-Time Priority Limit Order Book
    lob = LimitOrderBook("VN30F")
    lob.submit_order("SELL", "S1", 1250.50, 10)
    lob.submit_order("SELL", "S2", 1250.00, 5)
    lob.submit_order("BUY", "B1", 1249.50, 8)
    print("Pre-match (Bid, Ask, Spread):", lob.quote_spread())
    executions = lob.submit_order("BUY", "B2", 1250.50, 7)
    print("Executions:", executions)
    print("Post-match (Bid, Ask, Spread):", lob.quote_spread())
```

**Expected Output:**
```text
Top-3 Risk Alerts: [('TX-106', 97.8), ('TX-102', 94.2), ('TX-104', 89.7)]
Streaming Median Transaction Amount: $1055.00
Pre-match (Bid, Ask, Spread): (1249.5, 1250.0, 0.5)
Executions: ['MATCH 5 VN30F @ $1250.00 (B2 <-> S2)', 'MATCH 2 VN30F @ $1250.50 (B2 <-> S1)']
Post-match (Bid, Ask, Spread): (1249.5, 1250.5, 1.0)
```

---

## 8. Summary Checklist & Analytical Review Questions

### 8.1. Mastery Checklist

- [ ] **ADT vs. Implementation:** I can clearly separate the *Priority Queue ADT* (`insert`, `peek`, `extract_min`, `change_priority`) from its concrete underlying data structure (*Binary Heap*).
- [ ] **Dual Heap Invariants:** I can verify both the *Complete Binary Tree* structural property ($h = \lfloor \log_2 n \rfloor$) and the *Heap-Order* partial ordering property, and explain why a Binary Heap is **not** a Binary Search Tree.
- [ ] **0-Based Array Arithmetic:** I can derive and apply `parent(i) = (i - 1) // 2`, `left(i) = 2*i + 1`, `right(i) = 2*i + 2`, and the leaf index range `n // 2 .. n - 1` without off-by-one errors.
- [ ] **Logarithmic Restoration:** I can trace `_sift_up` and `_sift_down` by hand and explain why `_sift_down` in a Min-Heap must always swap with the *smaller* child.
- [ ] **Linear-Time `heapify`:** I can reproduce the formal proof showing that $\sum_{h=0}^{\lfloor \log_2 n \rfloor} \lceil n / 2^{h+1} \rceil \cdot O(h) = O(n)$ using $\sum_{h=0}^{\infty} h / 2^h = 2$.
- [ ] **Python `heapq` Idioms:** I know how to avoid tuple comparison `TypeError`s via `(priority, next(counter), item)`, simulate a Max-Heap cleanly, and solve Streaming Top-$K$ in $O(n \log k)$ time and $O(k)$ space.
- [ ] **Heap Sort Properties:** I can implement two-phase in-place Heap Sort using a Max-Heap, prove why it runs in $\Theta(n \log n)$ worst-case time and $O(1)$ space, and construct a counterexample demonstrating its instability.

---

### 8.2. Analytical & Complexity Review Questions

1. **Where Can the Maximum Element Reside in a Min-Heap?**  
   *Question:* In a valid Min-Heap containing $n$ distinct elements, which array index range must contain the **maximum** element? What is the exact time complexity to find the maximum element in a Min-Heap?  
   *Analytical Hint:* An internal node always has at least one child greater than itself; therefore, the maximum element must be one of the $\lceil n / 2 \rceil$ **leaves** (`A[n // 2 .. n - 1]`), requiring $\Theta(n)$ comparisons in the worst case.

2. **Why Bottom-Up `heapify` Cannot Run Backward with `_sift_up` in $O(n)$:**  
   *Question:* Suppose a student attempts to build a heap by running `_sift_up(i)` for $i = 0, 1, \dots, n - 1$. Construct an input sequence of $n$ numbers (e.g., strictly decreasing $[n, n-1, \dots, 1]$ for a Min-Heap) and prove that this top-down construction performs $\Omega(n \log n)$ swaps.

3. **Sorted Array vs. Min-Heap Equivalence:**  
   *Question:* Is every array sorted in non-decreasing order automatically a valid 0-based Min-Heap? Conversely, does performing a Pre-Order, In-Order, or Level-Order traversal of a Min-Heap always produce a sorted sequence? Justify both answers mathematically.

4. **$d$-ary Heaps Trade-Off Analysis:**  
   *Question:* A **$d$-ary heap** generalizes a binary heap so each internal node has up to $d$ children ($d \ge 2$) stored in a flat array. Derive the 0-based formulas for `parent(i)` and the $k$-th child ($1 \le k \le d$), state the new tree height $\Theta(\log_d n)$, and compare the worst-case comparison counts of `insert` vs. `extract_min`. Why is $d = 4$ often faster than $d = 2$ in Dijkstra's algorithm on dense graphs?

5. **Finding the $k$-th Largest Element — Three Heap Strategies:**  
   *Question:* Compare the asymptotic time and auxiliary space complexity of finding the $k$-th largest element in an array of size $n$ via: (a) sorting the array, (b) building a Max-Heap in $O(n)$ and calling `pop()` $k$ times, and (c) maintaining a bounded Min-Heap of size $k$ across the stream. For what regime of $k$ relative to $n$ (and streaming vs. in-memory constraints) is (b) faster than (c), and vice versa?

6. **Deleting an Arbitrary Index `i` from a Min-Heap:**  
   *Question:* Suppose someone overwrites `A[i] = A.pop()` to delete the element at an arbitrary index $i$ ($0 \le i < n - 1$) in a Min-Heap, and then calls **only** `_sift_down(i)`. Construct a concrete Min-Heap counterexample where `_sift_down(i)` does nothing, leaving the heap *invalid* because `A[i] < A[parent(i)]` required `_sift_up(i)` instead!

7. **Two-Heap Rolling Percentile Extension:**  
   *Question:* In `StreamingMedianTracker`, the two heaps maintain a $50\% / 50\%$ split. How would you modify the rebalancing invariant between `lower_max` and `upper_min` so that the structure tracks the **95th percentile (VaR / latency SLA)** of a financial transaction stream in $O(\log n)$ update time and $O(1)$ query time?
