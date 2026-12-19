# 📝 Practice Problems, Conceptual Quizzes & Coding Exercises: Priority Queues, Binary Heaps & Heap Sort

**Last updated:** December 19, 2026

> **Course:** Data Structures and Algorithms in Python (DSAI1002)  
> **Lecturer:** Dr. Minh Duc Vu (`minhvd@neu.edu.vn`) – Faculty of Data Science and Artificial Intelligence, National Economics University (NEU)  
> **Topic:** Part 07 – Priority Queues, Binary Heaps & Heap Sort  
> **References:** Goodrich, Tamassia & Goldwasser (2013), *Data Structures and Algorithms in Python*, Chapter 9; Cormen et al. (CLRS), *Introduction to Algorithms*, Chapter 6.  
> **Structure of this Document:**
> - **Part 1:** Conceptual Multiple-Choice Quizzes (12 questions `Quiz 01`–`Quiz 12` with detailed answers and explanations)
> - **Part 2:** Theoretical & Analytical Problems (5 in-depth mathematical proofs, execution traces, and architectural design analyses `T1`–`T5`)
> - **Part 3:** Core ADT Implementation & Operations (`C01`–`C03`: From-Scratch Min/Max-Heap, In-Place Heap Sort, Indexed Priority Queue)
> - **Part 4:** Coding Practice – Easy Level (6 curated LeetCode & GeeksforGeeks problems `01`–`06` with complete Python solutions)
> - **Part 5:** Coding Practice – Medium & Hard Level (6 canonical LeetCode & GeeksforGeeks problems `07`–`12` with complete Python solutions)

---

## 📌 Coding Problem Set Index (LeetCode & GeeksforGeeks)

### Group I: Core Data Structures & ADT Operations

| No. | Problem Name | Structure | Core Operations | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| C01 | **Design Binary Min-Heap & Max-Heap from Scratch** | Binary Heap | `push`, `pop`, `peek`, `delete_at`, `heapify` in $O(n)$ | — | [GfG Binary Heap Ops](https://www.geeksforgeeks.org/problems/operations-on-binary-min-heap/1) \| [GfG Build Heap](https://www.geeksforgeeks.org/problems/building-heap-from-array/1) |
| C02 | **In-Place Heap Sort Implementation** | Max-Heap | Phase 1 $O(n)$ `heapify` + Phase 2 $O(n \log n)$ extraction, $O(1)$ space | [#912](https://leetcode.com/problems/sort-an-array/) | [GfG Heap Sort](https://www.geeksforgeeks.org/problems/heap-sort/1) |
| C03 | **Indexed Priority Queue** | Indexed Min-PQ | Bidirectional `_heap` $\leftrightarrow$ `_pos` map, $O(\log n)$ `update_priority` & `remove(key)` | — | [GfG Indexed PQ](https://www.geeksforgeeks.org/indexed-priority-queue-with-implementation/) |

### Group II: Hands-on Coding Practice – Easy Level

| No. | Problem Name | Difficulty | Core Technique | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| 01 | **Kth Largest Element in a Stream** | 🟢 Easy | Bounded Min-Heap of capacity $k$ (`heapreplace`) | [#703](https://leetcode.com/problems/kth-largest-element-in-a-stream/) | [GfG Practice](https://www.geeksforgeeks.org/problems/kth-largest-element-in-a-stream2220/1) |
| 02 | **Last Stone Weight** | 🟢 Easy | Max-Heap Simulation via Sign Negation (`-w`) | [#1046](https://leetcode.com/problems/last-stone-weight/) | [GfG Practice](https://www.geeksforgeeks.org/problems/last-stone-weight/1) |
| 03 | **Relative Ranks** | 🟢 Easy | Max-Heap Extraction of `(-score, index)` Pairs | [#506](https://leetcode.com/problems/relative-ranks/) | [GfG Practice](https://www.geeksforgeeks.org/relative-ranks/) |
| 04 | **Take Gifts From the Richest Pile / Minimum Cost of Ropes** | 🟢 Easy | Greedy Extremum Extraction & Re-insertion (`heapreplace` / Huffman) | [#2558](https://leetcode.com/problems/take-gifts-from-the-richest-pile/) | [GfG Min Cost Ropes](https://www.geeksforgeeks.org/problems/minimum-cost-of-ropes-1587115620/1) |
| 05 | **Check if an Array Represents a Binary Max-Heap** | 🟢 Easy | 0-Based Internal Node Invariant Check ($0 \dots \lfloor n/2 \rfloor - 1$) | — | [GfG Array Heap](https://www.geeksforgeeks.org/problems/does-array-represent-heap4345/1) |
| 06 | **The K Weakest Rows / Delete Greatest Value in Each Row** | 🟢 Easy | Binary Search + Bounded Heap `(strength, row)` | [#1337](https://leetcode.com/problems/the-k-weakest-rows-in-a-matrix/) \| [#2500](https://leetcode.com/problems/delete-greatest-value-in-each-row/) | [GfG Practice](https://www.geeksforgeeks.org/find-k-weakest-rows-in-a-matrix/) |

### Group III: Hands-on Coding Practice – Medium & Hard Level

| No. | Problem Name | Difficulty | Core Technique | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| 07 | **Kth Largest Element in an Array** | 🟡 Medium | Bounded Min-Heap of fixed size $k$ ($O(n \log k)$ time, $O(k)$ space) | [#215](https://leetcode.com/problems/kth-largest-element-in-an-array/) | [GfG Practice](https://www.geeksforgeeks.org/problems/k-largest-elements4206/1) |
| 08 | **Top K Frequent Elements** | 🟡 Medium | Frequency Hash Map + Bounded Min-Heap of size $k$ | [#347](https://leetcode.com/problems/top-k-frequent-elements/) | [GfG Practice](https://www.geeksforgeeks.org/problems/top-k-frequent-elements-in-array/1) |
| 09 | **K Closest Points to Origin** | 🟡 Medium | Bounded Max-Heap of size $k$ on Squared Euclidean Distance | [#973](https://leetcode.com/problems/k-closest-points-to-origin/) | [GfG Practice](https://www.geeksforgeeks.org/problems/k-closest-points-to-origin--172242/1) |
| 10 | **Task Scheduler** | 🟡 Medium | Max-Heap of Frequencies + FIFO Cooldown `deque` | [#621](https://leetcode.com/problems/task-scheduler/) | [GfG Practice](https://www.geeksforgeeks.org/problems/task-scheduler/1) |
| 11 | **Merge K Sorted Lists / Arrays** | 🔴 Hard | Min-Heap $K$-Way Merge with Tuple Tie-Breaker `(val, idx, node)` | [#23](https://leetcode.com/problems/merge-k-sorted-lists/) | [GfG Merge K Arrays](https://www.geeksforgeeks.org/problems/merge-k-sorted-arrays/1) |
| 12 | **Find Median from Data Stream** | 🔴 Hard | Symmetric Two-Heap Partitioning (Max-Heap `lower` + Min-Heap `upper`) | [#295](https://leetcode.com/problems/find-median-from-data-stream/) | [GfG Stream Median](https://www.geeksforgeeks.org/problems/find-median-in-a-stream-1587115620/1) |

---

# Part 1: Conceptual Multiple-Choice Quizzes

### Quiz 01. Priority Queue ADT vs. FIFO Queue and Balanced BST
Which of the following statements **most accurately** distinguishes the **Priority Queue Abstract Data Type (ADT)** implemented via an array-backed **Binary Heap** from a standard **FIFO Queue** and a **Balanced Binary Search Tree (BST)**?

- [ ] A. A Priority Queue always extracts the earliest arriving element like a FIFO Queue, except it uses a binary tree instead of a circular buffer.
- [ ] B. Unlike a FIFO Queue that serves elements strictly in chronological arrival order, a Priority Queue extracts the element with the extremal priority key; when backed by a Binary Heap, it relaxes the BST's *total ordering* into a *partial ordering*, achieving $O(1)$ `peek`, $O(\log n)$ `push`/`pop`, $O(n)$ bulk construction, and zero pointer overhead.
- [ ] C. A Binary Heap enforces total ordering between left and right subtrees, supporting $O(\log n)$ exact search for any arbitrary key just like an AVL tree.
- [ ] D. Implementing a Priority Queue with a sorted dynamic array outperforms a Binary Heap in both insertion and extremum extraction.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- A **FIFO Queue** processes requests purely by arrival timestamp (*First-In, First-Out*), ignoring urgency. A **Priority Queue ADT** associates each item with an orderable priority key and always extracts the minimum (Min-PQ) or maximum (Max-PQ) key.
- A **Balanced BST** (AVL or Red-Black Tree) enforces a *total order* ($\text{left} < \text{node} < \text{right}$), carrying 2–3 node pointers per element and requiring $O(n \log n)$ bulk construction. By contrast, a **Binary Heap** enforces only a *partial order* (every parent dominates its children, with no ordering constraint between left and right siblings), allowing compact flat-array storage, superior CPU cache locality, and linear $O(n)$ bulk construction.
- Option C is false because searching for an arbitrary element in a Binary Heap requires $O(n)$ worst-case time. Option D is false because inserting into a sorted array incurs $O(n)$ element shifts.

</details>

---

### Quiz 02. Dual Heap Invariants and Height Bound of a Complete Binary Tree
A **Binary Heap** storing $n \ge 1$ elements must simultaneously satisfy the Structural Property (*Complete Binary Tree*) and the Heap-Order Property. What is the exact height $h$ (measured as the maximum number of edges from root to leaf) of an $n$-element Binary Heap?

- [ ] A. $h = \lceil \log_2(n + 1) \rceil$, which can degenerate to $h = n - 1$ when keys are inserted in strictly sorted order.
- [ ] B. $h = \lfloor \log_2 n \rfloor$ across **all** inputs, never degenerating to $O(n)$.
- [ ] C. $h = \lfloor n / 2 \rfloor$.
- [ ] D. $h = \log_2 n + 1$ exclusively when $n$ is an exact power of $2$.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
By the structural property, a Complete Binary Tree of height $h$ completely fills all levels $0, 1, \dots, h - 1$ and populates level $h$ contiguously from left to right. Therefore, the total node count $n$ satisfies the tight sandwich inequality:
$$2^h \le n \le 2^{h+1} - 1 \implies h \le \log_2 n < h + 1 \implies h = \lfloor \log_2 n \rfloor$$
Because the tree topology of a complete binary tree is uniquely determined by $n$ alone (independent of key insertion order, unlike an unbalanced BST), a Binary Heap **never** degenerates to a linear chain of height $O(n)$.

</details>

---

### Quiz 03. Array Index Mapping Formulas: 0-Based vs. 1-Based Conventions
When mapping a complete binary tree onto a contiguous array, confusing **0-based indexing** (standard in Python `list` and `heapq`) with **1-based indexing** (used in textbooks like CLRS) causes classic off-by-one bugs. Which pair of `(parent(i), left(i), right(i))` formulas is **completely accurate**?

- [ ] A. **0-based:** `((i - 1) // 2, 2*i + 1, 2*i + 2)` | **1-based:** `(i // 2, 2*i, 2*i + 1)`
- [ ] B. **0-based:** `(i // 2, 2*i + 1, 2*i + 2)` | **1-based:** `((i - 1) // 2, 2*i, 2*i + 1)`
- [ ] C. **0-based:** `((i - 1) // 2, 2*i, 2*i + 1)` | **1-based:** `(i // 2, 2*i + 1, 2*i + 2)`
- [ ] D. **0-based:** `(i // 2, 2*i, 2*i + 1)` for both conventions.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: A**

**Explanation:**
- Under **1-based indexing** (root at index `1`, index `0` unused): left child is $2i$, right child is $2i + 1$, and parent for $i > 1$ is $\lfloor i / 2 \rfloor$ (`i // 2`).
- Under **0-based indexing** (root at index `0` in Python): every node index shifts down by $1$. A 0-based index $i$ corresponds to 1-based position $(i + 1)$:
  - Left child: $2(i + 1) - 1 = 2i + 1$.
  - Right child: $[2(i + 1) + 1] - 1 = 2i + 2$.
  - Parent (for $i > 0$): $\lfloor (i + 1) / 2 \rfloor - 1 = \lfloor (i - 1) / 2 \rfloor$ (`(i - 1) // 2`).
- Quick sanity check at $i = 2$ (right child of root `0` in 0-based): `(2 - 1) // 2 = 0` (correct!), whereas the buggy formula `2 // 2 = 1` erroneously assigns node `1` as the parent of node `2`!

</details>

---

### Quiz 04. Leaf Index Range in a 0-Based Binary Heap
Given an $n$-element Binary Heap stored in a 0-indexed array `A[0 .. n - 1]`, what is the exact index range of all **leaf nodes**, and how many leaves exist?

- [ ] A. From `n // 2 + 1` to `n - 1` (containing $\lfloor n / 2 \rfloor$ leaves).
- [ ] B. From `(n - 1) // 2` to `n - 1` (containing $\lceil n / 2 \rceil + 1$ leaves).
- [ ] C. From `n // 2` to `n - 1` (containing $n - \lfloor n / 2 \rfloor = \lceil n / 2 \rceil$ leaves), while the last internal node sits at index `(n // 2) - 1`.
- [ ] D. Exclusively the nodes residing at the deepest level $h = \lfloor \log_2 n \rfloor$.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: C**

**Explanation:**
- Node $i$ is a **leaf** if and only if it has no left child (since a complete binary tree fills children from left to right, lacking a left child guarantees no right child):
  $$2i + 1 \ge n \iff 2i \ge n - 1 \iff i \ge \frac{n - 1}{2}$$
  For integer $i$, $i \ge (n - 1)/2$ is algebraically equivalent to $i \ge \lfloor n / 2 \rfloor$ (`n // 2`) for both even and odd $n$!
- Consequently:
  - **Internal nodes** span indices `0 .. (n // 2) - 1` ($\lfloor n / 2 \rfloor$ nodes).
  - **Leaf nodes** span indices `n // 2 .. n - 1` ($n - \lfloor n / 2 \rfloor = \lceil n / 2 \rceil$ nodes—at least half of the entire heap!).
- Note: Option D is a classic misconception—whenever the bottom level $h$ is only partially filled, the rightmost nodes on level $h - 1$ have no children and are also leaves!

</details>

---

### Quiz 05. Where Can the MAXIMUM Element Reside in a Min-Heap?
Consider a valid **Min-Heap** storing $n$ distinct elements ($n \ge 2$). Where must the **maximum** element reside, and what is the tight asymptotic worst-case time complexity to find it (without auxiliary tracking structures)?

- [ ] A. Always at the final array slot `A[n - 1]`, found in $O(1)$ time.
- [ ] B. Always one of the two children of the last internal node, found in $O(\log n)$ time.
- [ ] C. Strictly among the $\lceil n / 2 \rceil$ **leaf nodes** in the slice `A[n // 2 .. n - 1]`, requiring $\Theta(n)$ comparisons in the worst case.
- [ ] D. Potentially at any internal node at depth $1$ or depth $2$.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: C**

**Explanation:**
- Suppose for contradiction that the global maximum $M$ sits at an **internal node** $u$ ($0 \le u \le \lfloor n / 2 \rfloor - 1$). By definition, $u$ has at least a left child $v = 2u + 1 < n$. Since keys are distinct and the Min-Heap invariant guarantees $A[u] < A[v]$, we obtain $M < A[v]$—contradicting the maximality of $M$!
- Therefore, the maximum element must reside at one of the **leaves** in `A[n // 2 .. n - 1]`.
- Because a Min-Heap enforces zero relative ordering across distinct root-to-leaf branches, *any* of the $\lceil n / 2 \rceil$ leaves can hold the global maximum. Scanning all $\lceil n / 2 \rceil$ leaves requires $\lceil n / 2 \rceil - 1 = \Theta(n)$ comparisons in the worst case.

</details>

---

### Quiz 06. Mechanics of `_sift_up` vs. `_sift_down` in a Min-Heap
During `_sift_down(i)` on a **Min-Heap**, suppose node $i$ has two children `left` and `right`, and **both** children have keys strictly smaller than `A[i]` (`A[left] < A[i]` and `A[right] < A[i]`). Which swap rule is **mandatory** to preserve the Min-Heap invariant?

- [ ] A. Always swap `A[i]` with the left child `A[left]` to prioritize left-leaning completeness.
- [ ] B. Strictly swap `A[i]` with the **smaller of the two children** (`min(A[left], A[right])`).
- [ ] C. Strictly swap `A[i]` with the larger of the two children.
- [ ] D. Invoke `_sift_up` recursively on both children simultaneously.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
Suppose at node $i$ we have `A[i] = 50`, `A[left] = 20`, and `A[right] = 10`.
- If we mistakenly swap `A[i]` with `A[left] = 20`, then `20` moves up to become the new parent at index $i$ while the right child remains `10`. Now `A[parent] = 20 > 10 = A[right]`, **immediately violating the Min-Heap invariant**!
- Conversely, promoting the smaller child (`10`) to index $i$ guarantees $10 \le 20$ and $10 < 50$, satisfying the Min-Heap property with respect to both subtrees! Each downward step performs at most $2$ key comparisons, bounding `_sift_down` to $2h = O(\log n)$ time.

</details>

---

### Quiz 07. Subtlety of Arbitrary Index Deletion `delete_at(i)` in a Min-Heap
To delete the element at an arbitrary index $i$ ($0 \le i < n - 1$) in a 0-based Min-Heap `A`, a developer overwrites `A[i] = A.pop()` and then invokes **only** `_sift_down(i)`. Is this implementation correct?

- [ ] A. Yes; `heappop()` also calls only `_sift_down(0)`, so the same logic applies to any index $i$.
- [ ] B. No! Because the replacement element `last` comes from a potentially unrelated branch of the tree, it can be **strictly smaller than `A[parent(i)]`**; calling only `_sift_down(i)` terminates immediately and leaves an upward heap violation, so one must invoke `_sift_up(i)` when `i > 0` and `A[i] < A[(i - 1) // 2]` (and `_sift_down(i)` otherwise).
- [ ] C. No; deleting an arbitrary index always requires rebuilding the entire heap via $O(n)$ `heapify(A)`.
- [ ] D. No; overwriting `A[i]` with `A.pop()` destroys the Complete Binary Tree structural property.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
When popping the root (`i = 0`), node `0` has no parent, so the replacement value can only travel downward (`_sift_down(0)`). At an arbitrary index $i > 0$, however, the last array element `last` may originate from a completely different subtree with much smaller keys than `A[parent(i)]`!
- **Concrete Counterexample:** Consider the valid Min-Heap `A = [1, 10, 2, 20, 30, 3]`:
  - Root `1` has left child `10` (idx `1`, whose children are `20` at idx `3` and `30` at idx `4`) and right child `2` (idx `2`, whose left child is `3` at idx `5`—the last element).
  - Delete index `3` (`20`): `last = A.pop() = 3` overwrites `A[3]`, yielding `[1, 10, 2, 3, 30]`.
  - Index `3` is a leaf, so `_sift_down(3)` **does nothing**! Yet `A[1] = 10 > 3 = A[3]`, leaving a corrupted Min-Heap!
- **Correct $O(\log n)$ Fix:** After `A[i] = last`, check `if i > 0 and A[i] < A[(i - 1) // 2]: _sift_up(i)` else `_sift_down(i)`.

</details>

---

### Quiz 08. Floyd's Bottom-Up `heapify` $\Theta(n)$ vs. $n$ Successive `heappush` Calls $\Theta(n \log n)$
Given an arbitrary array of $n$ unsorted elements, why does **Floyd's Bottom-Up `heapify`** build a valid Binary Heap in linear $\Theta(n)$ time, whereas inserting $n$ elements sequentially via `heappush` (`_sift_up`) requires $\Theta(n \log n)$ time in the worst case?

- [ ] A. Because Python's `heapify` is implemented in C whereas `heappush` is written in pure Python.
- [ ] B. Because `heapify` skips all $\lceil n / 2 \rceil$ leaves (zero work for half the array!) and executes `_sift_down` so the most populous bottom levels travel only $O(1)$ edges ($\sum h / 2^h = 2$), whereas `_sift_up` forces up to $\lceil n / 2 \rceil$ bottom-level leaves to bubble all the way up $\lfloor \log_2 n \rfloor$ levels to the root.
- [ ] C. Because `heapify` pre-sorts the array using Radix Sort before forming the heap.
- [ ] D. Both methods actually share the same $\Theta(n \log n)$ worst-case asymptotic complexity.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
The asymptotic gap stems from **how much work is assigned to the bottom levels where almost all nodes live**:
- **Bottom-Up (`_sift_down`):** Per-node work is proportional to **node height $h$** (distance down to the leaves). Roughly $n/2$ nodes have $h = 0$ (0 swaps), $n/4$ nodes have $h = 1$ ($\le 1$ swap), $n/8$ nodes have $h = 2$ ($\le 2$ swaps), and only $1$ root node has height $\lfloor \log_2 n \rfloor$. The total work converges linearly: $\sum_{h=0}^{\lfloor \log_2 n \rfloor} \frac{n}{2^{h+1}} h \le \frac{n}{2} \sum_{h=0}^{\infty} \frac{h}{2^h} = \frac{n}{2} \cdot 2 = n = O(n)$.
- **Top-Down (`_sift_up`):** Per-node work is proportional to **node depth $d$** (distance up to the root). Half of all inserted elements ($n/2$ bottom nodes) sit at depth $d \approx \log_2 n$. On a strictly decreasing sequence (for a Min-Heap), every new element bubbles all the way to index `0`, performing $\ge \frac{n}{2}(\lfloor \log_2 n \rfloor - 1) = \Theta(n \log n)$ swaps!

</details>

---

### Quiz 09. Why Ascending In-Place Heap Sort Uses a Max-Heap Instead of a Min-Heap
When implementing **Heap Sort** to sort an $n$-element array `arr` in **ascending order** in-place ($O(1)$ auxiliary memory), why does Phase 1 construct a **Max-Heap** rather than a Min-Heap?

- [ ] A. Max-Heap comparisons execute twice as fast as Min-Heap comparisons on modern 64-bit ALUs.
- [ ] B. In a Max-Heap, the largest remaining element resides at `arr[0]`; swapping `arr[0]` into the newly vacated slot `arr[end]` at the back of the shrinking heap places the maximum element **directly into its final sorted position** with zero extra arrays and zero $O(n)$ shifts.
- [ ] C. A Min-Heap cannot be used to sort numbers in ascending order even if $O(n)$ extra memory is permitted.
- [ ] D. Programming language standard libraries only allow `_sift_down` on Max-Heaps.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
In-place Heap Sort dynamically partitions `arr[0 .. n - 1]` into two contiguous regions:
$$\underbrace{\text{arr}[0 \dots \text{end}]}_{\text{Active Max-Heap Prefix}} \;\Big|\; \underbrace{\text{arr}[\text{end} + 1 \dots n - 1]}_{\text{Sorted Ascending Suffix}}$$
Extracting the maximum from `arr[0]` shrinks the heap boundary by $1$, vacating `arr[end]`—which is *precisely* where the largest remaining element belongs in an ascending array! Swapping `arr[0] <-> arr[end]` and sifting down `arr[0]` within `[0 .. end - 1]` achieves true **$O(1)$-space in-place sorting**. (Using an in-place Min-Heap in the same fashion places the smallest elements at the back, sorting the array in **descending** order).

</details>

---

### Quiz 10. Worst-Case Complexity, Auxiliary Space, and Stability of Heap Sort
Which combination of algorithmic properties **accurately** characterizes iterative **In-Place Heap Sort** on an array of $n$ elements?

- [ ] A. Worst-case time $\Theta(n \log n)$, auxiliary space $O(1)$, **Unstable**.
- [ ] B. Worst-case time $\Theta(n^2)$, auxiliary space $O(1)$, Unstable.
- [ ] C. Worst-case time $\Theta(n \log n)$, auxiliary space $O(n)$, **Stable**.
- [ ] D. Worst-case time $\Theta(n \log n)$, auxiliary space $O(1)$, **Stable**.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: A**

**Explanation:**
- **Worst-Case Time:** Phase 1 (`build_max_heap`) runs in $O(n)$ time, and Phase 2 performs $n - 1$ extractions in $\sum_{k=1}^{n-1} O(\log k) = O(n \log n)$ time. Unlike Quick Sort (whose worst case degrades to $\Theta(n^2)$), Heap Sort provides an ironclad $\Theta(n \log n)$ worst-case guarantee.
- **Auxiliary Space:** An iterative `_sift_down` implementation uses only a fixed handful of integer index variables, requiring strictly $O(1)$ extra space (unlike Merge Sort's $O(n)$ buffer).
- **Stability:** **Unstable**, because long-range swaps `arr[0] <-> arr[end]` leapfrog equal-key elements sitting in the interior of the array, reversing their original relative order (e.g., `[2_A, 2_B, 1_C] -> [1_C, 2_B, 2_A]`).

</details>

---

### Quiz 11. Python `heapq` Min-Heap Nature & Tuple Tie-Breaking Hazard
Consider the following Python snippet scheduling emergency tasks with Python's built-in `heapq` module:
```python
import heapq
pq = []
heapq.heappush(pq, (1, {"task": "Backup-DB"}))
heapq.heappush(pq, (1, {"task": "Send-Alert"}))
```
What occurs when the second `heappush` executes, and what is the canonical engineering fix?

- [ ] A. It runs cleanly and automatically breaks ties in FIFO arrival order (`"Backup-DB"` first).
- [ ] B. Because `heapq` is a Max-Heap, `"Send-Alert"` is placed ahead of `"Backup-DB"`.
- [ ] C. It raises `TypeError: '<' not supported between instances of 'dict' and 'dict'` because equal priority keys (`1 == 1`) cause Python's lexicographical tuple comparison to fall through to the dictionary payloads; the canonical fix inserts a monotonic sequence counter `(priority, next(counter), payload)` via `itertools.count()`.
- [ ] D. It raises `KeyError` because `heapq` forbids storing `tuple` objects.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: C**

**Explanation:**
- Python compares tuples **lexicographically** element-by-element: `(p1, d1) < (p2, d2)` first evaluates `p1 < p2`. Whenever `p1 == p2` (a priority tie!), Python proceeds to evaluate `d1 < d2`. Because `dict` instances (and most custom domain objects without `__lt__`) do not define `<`, Python crashes at runtime with `TypeError`!
- **Canonical 3-Tuple Idiom:** Store `(priority, next(counter), payload)` where `counter = itertools.count()`. Because two counter integers are *never* equal, tuple comparison always resolves at index `1`, **never** touches `payload`, and automatically enforces FIFO tie-breaking stability among equal-priority items!

</details>

---

### Quiz 12. Min-Heap vs. Max-Heap Choice for Streaming Top-$K$
An unbounded financial telemetry stream emits $N = 10^9$ transactions (far exceeding available RAM), and we must continuously maintain the **$K = 50$ LARGEST transactions** seen so far. Which heap architecture is **optimal and correct**?

- [ ] A. Maintain a **Max-Heap bounded to capacity $K$**: whenever a new item exceeds `heap[0]`, pop `heap[0]` and push the new item.
- [ ] B. Maintain a **Min-Heap bounded to capacity $K$**: the root `heap[0]` acts as the *gatekeeper threshold* (the smallest among the current Top-$K$); any incoming item `x <= heap[0]` is rejected in $O(1)$ time, while `x > heap[0]` evicts `heap[0]` via `heapreplace` in $O(\log K)$ time, achieving $O(N \log K)$ total time and $O(K)$ memory.
- [ ] C. Collect all $N$ items into an array, run $O(N)$ `heapify` to build a Max-Heap, and pop $K$ times to achieve $O(K)$ memory.
- [ ] D. Re-sort the list after each transaction using Timsort in $O(N \log N)$ time.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
This is the quintessential "inverted heap polarity" pattern in algorithm design:
- **Tracking Top-$K$ LARGEST $\implies$ Use a Bounded Min-Heap of capacity $K$!** Why? To decide whether a new candidate `x` deserves admission into the elite club of $K$ largest items, we must compare `x` against the **weakest (smallest) member currently inside the Top-$K$**, and evict that weakest member if `x` is larger. A Min-Heap exposes the exact minimum of the Top-$K$ at `heap[0]` in $O(1)$ time and replaces it in $O(\log K)$ time!
- Option A is a classic bug: popping the root of a Max-Heap evicts the *largest* item seen so far (or if evicting when `x < heap[0]`, computes the **Bottom-$K$ smallest** items!).
- Option C consumes $O(N)$ RAM (tens of gigabytes for $10^9$ objects), violating streaming memory constraints.

</details>

---

---

# Part 2: Theoretical & Analytical Problems

## Problem T1. Step-by-Step Trace of Floyd's Bottom-Up `heapify` vs. Top-Down Insertions on a 10-Element Array

### Problem Statement
Consider the following 10-element array of distinct integers:
$$A = [42,\; 35,\; 28,\; 19,\; 25,\; 14,\; 8,\; 10,\; 5,\; 2]$$

1. **Method 1 (Floyd's Bottom-Up `heapify`):** Trace the in-place transformation of $A$ into a 0-based **Min-Heap** by invoking `_sift_down(i)` backward from the last internal node down to index `0`. At each step `i`, record the resulting array state, exact element-to-element key comparisons, and exact swap count.
2. **Method 2 (Top-Down Sequential Insertions):** Starting from an empty Min-Heap `H = []`, insert each element of $A$ sequentially from left to right via `push(x)` (`_sift_up`). Record the array state after each insertion, total element-to-element key comparisons, and total swaps.
3. **Structural Comparison:** Do the two methods produce identical final arrays? Explain mathematically why two completely valid heap-construction algorithms can yield distinct underlying arrays for the exact same input set.

<details>
<summary><strong>Detailed Solution</strong></summary>

### 1. Method 1: Floyd's Bottom-Up `heapify`

For $n = 10$, leaves occupy indices `10 // 2 = 5` through `9` (`[14, 8, 10, 5, 2]`). The last internal node sits at `(10 // 2) - 1 = 4`. We run `_sift_down(i)` for $i = 4, 3, 2, 1, 0$ (at each downward level, comparing `A[left] < A[smallest]`, and if `right < n`, comparing `A[right] < A[smallest]`):

| Step `i` | Node & Children Inspected | `_sift_down(i)` Execution Trace | Array `A` After Step `i` | Comps | Swaps |
|:---:|:---|:---|:---|:---:|:---:|
| Initial | — | — | `[42, 35, 28, 19, 25, 14, 8, 10, 5, 2]` | 0 | 0 |
| `i = 4` | `A[4]=25`; left child `A[9]=2` (no right child) | Compare `2 < 25` $\to$ swap `A[4] <-> A[9]`. Reach `idx=9` (leaf) $\to$ stop. | `[42, 35, 28, 19, 2, 14, 8, 10, 5, 25]` | 1 | 1 |
| `i = 3` | `A[3]=19`; children `A[7]=10`, `A[8]=5` | Compare `10 < 19` (current smallest: `10`), `5 < 10` (smallest: `5` at `idx=8`). Swap `19 <-> 5`. Reach `idx=8` (leaf) $\to$ stop. | `[42, 35, 28, 5, 2, 14, 8, 10, 19, 25]` | 2 | 1 |
| `i = 2` | `A[2]=28`; children `A[5]=14`, `A[6]=8` | Compare `14 < 28`, `8 < 14` $\to$ smaller child is `8` (`idx=6`). Swap `28 <-> 8`. Reach `idx=6` (leaf) $\to$ stop. | `[42, 35, 8, 5, 2, 14, 28, 10, 19, 25]` | 2 | 1 |
| `i = 1` | `A[1]=35`; children `A[3]=5`, `A[4]=2` | Level 1: `5 < 35`, `2 < 5` $\to$ swap `35 <-> 2` (down to `idx=4`).<br>Level 2 (`idx=4`): left child `A[9]=25`; `25 < 35` $\to$ swap `35 <-> 25` (`idx=9`, leaf). | `[42, 2, 8, 5, 25, 14, 28, 10, 19, 35]` | $2 + 1 = 3$ | 2 |
| `i = 0` | `A[0]=42`; children `A[1]=2`, `A[2]=8` | Level 1 (`idx=0`): `2 < 42`, `8 < 2` (false) $\to$ swap `42 <-> 2` (to `idx=1`).<br>Level 2 (`idx=1`): children `A[3]=5`, `A[4]=25`; `5 < 42`, `25 < 5` (false) $\to$ swap `42 <-> 5` (to `idx=3`).<br>Level 3 (`idx=3`): children `A[7]=10`, `A[8]=19`; `10 < 42`, `19 < 10` (false) $\to$ swap `42 <-> 10` (`idx=7`, leaf). | `[2, 5, 8, 10, 25, 14, 28, 42, 19, 35]` | $2 + 2 + 2 = 6$ | 3 |
| **Total** | | **Final Floyd's Bottom-Up Min-Heap** | **`[2, 5, 8, 10, 25, 14, 28, 42, 19, 35]`** | **14** | **8** |

### 2. Method 2: Top-Down Sequential Insertions (`heappush` One by One)

Each element is appended to `H` and sifted upward via `_sift_up` (comparing against `parent = (idx - 1) // 2` until `H[idx] >= H[parent]` or `idx == 0`):

| Step | Inserted `x` | `_sift_up` Bubble Path | Array `H` After Insertion | Comps | Swaps |
|:---:|:---:|:---|:---|:---:|:---:|
| 1 | `42` | Root `idx=0` (0 comparisons) | `[42]` | 0 | 0 |
| 2 | `35` | `35 < 42` (`idx 1 -> 0`) | `[35, 42]` | 1 | 1 |
| 3 | `28` | `28 < 35` (`idx 2 -> 0`) | `[28, 42, 35]` | 1 | 1 |
| 4 | `19` | `19 < 42` (`3 -> 1`), `19 < 28` (`1 -> 0`) | `[19, 28, 35, 42]` | 2 | 2 |
| 5 | `25` | `25 < 28` (`4 -> 1`), `25 >= 19` (`1` stops) | `[19, 25, 35, 42, 28]` | 2 | 1 |
| 6 | `14` | `14 < 35` (`5 -> 2`), `14 < 19` (`2 -> 0`) | `[14, 25, 19, 42, 28, 35]` | 2 | 2 |
| 7 | `8` | `8 < 19` (`6 -> 2`), `8 < 14` (`2 -> 0`) | `[8, 25, 14, 42, 28, 35, 19]` | 2 | 2 |
| 8 | `10` | `10 < 42` (`7 -> 3`), `10 < 25` (`3 -> 1`), `10 >= 8` (`1` stops) | `[8, 10, 14, 25, 28, 35, 19, 42]` | 3 | 2 |
| 9 | `5` | `5 < 25` (`8 -> 3`), `5 < 10` (`3 -> 1`), `5 < 8` (`1 -> 0`) | `[5, 8, 14, 10, 28, 35, 19, 42, 25]` | 3 | 3 |
| 10 | `2` | `2 < 28` (`9 -> 4`), `2 < 8` (`4 -> 1`), `2 < 5` (`1 -> 0`) | `[2, 5, 14, 10, 8, 35, 19, 42, 25, 28]` | 3 | 3 |
| **Total** | | **Final Top-Down Insertions Min-Heap** | **`[2, 5, 14, 10, 8, 35, 19, 42, 25, 28]`** | **19** | **17** |

### 3. Structural Tree Comparison & Mathematical Justification

```text
   Floyd's Bottom-Up Min-Heap                  Top-Down Insertions Min-Heap
   (14 comparisons, 8 swaps)                   (19 comparisons, 17 swaps)

              [2]                                         [2]
            /     \                                     /     \
         [5]       [8]                               [5]       [14]
        /   \     /   \                             /   \     /    \
     [10]  [25] [14]  [28]                       [10]   [8] [35]  [19]
     /  \   /                                    /  \   /
  [42][19][35]                                [42][25][28]
```

- **Non-Uniqueness of Valid Heaps (Partial Ordering):** Although `[2, 5, 8, 10, 25, 14, 28, 42, 19, 35]` and `[2, 5, 14, 10, 8, 35, 19, 42, 25, 28]` differ at 6 out of 10 positions, **both trees satisfy $A[\text{parent}(i)] \le A[i]$ for all $1 \le i \le 9$**. Because the Heap-Order Property specifies only a **partial order** along ancestor-descendant paths—imposing *zero* ordering constraint between left and right subtrees—many distinct valid Min-Heap configurations exist for the same set of $n$ keys, depending on which construction trajectory was executed.
- **Efficiency Contrast:** Even at $n = 10$, Floyd's bottom-up algorithm executes **more than $2\times$ fewer swaps** ($8$ swaps vs. $17$ swaps) and $26\%$ fewer key comparisons ($14$ vs. $19$).

</details>

---

## Problem T2. Rigorous Mathematical Proof: $\Theta(n)$ Bottom-Up `build_heap` vs. $\Theta(n \log n)$ Top-Down Insertions

### Problem Statement
1. Prove formally using infinite series differentiation that **Floyd's Bottom-Up `build_heap`** runs in $\Theta(n)$ worst-case time on any $n$-element input array.
2. Construct an explicit worst-case $n$-element input sequence and prove formally that **Top-Down heap construction** ($n$ consecutive `_sift_up` insertions) performs $\Omega(n \log n)$ swaps, establishing a tight worst-case time complexity of $\Theta(n \log n)$.

<details>
<summary><strong>Detailed Solution</strong></summary>

### 1. Proof that Floyd's Bottom-Up `build_heap` Runs in $\Theta(n)$ Worst-Case Time

#### a) Lower Bound $\Omega(n)$
The loop `for i in range((n // 2) - 1, -1, -1)` unconditionally visits all $\lfloor n / 2 \rfloor$ internal nodes and performs at least $\Omega(1)$ index arithmetic and child comparisons per internal node. Hence $T_{\text{Floyd}}(n) = \Omega(n)$.

#### b) Upper Bound $O(n)$
Let $H = \lfloor \log_2 n \rfloor$ denote the height of the $n$-node complete binary tree. Group all nodes by their **height $h$** (the maximum number of downward edges from that node to a leaf, $0 \le h \le H$):
- In an $n$-node complete binary tree, the number of nodes at height $h$ is bounded above by:
  $$N(h) \le \left\lceil \frac{n}{2^{h+1}} \right\rceil$$
- Executing `_sift_down` on a node at height $h$ traverses at most $h$ edges downward, performing at most $h$ swaps and at most $2h$ key comparisons, costing $O(h)$ operations.

To eliminate the ceiling cleanly without loose approximations, embed the $n$-node complete binary tree into the smallest **perfect binary tree** of height $H$ containing $n' = 2^{H+1} - 1$ nodes (note that $2^H \le n \implies n' + 1 = 2^{H+1} \le 2n$; padding missing bottom leaves can only *increase* the maximum possible sift-down distances). In a perfect binary tree of height $H$, the exact number of nodes at height $h$ is $2^{H - h} = \frac{n' + 1}{2^{h+1}} \le \frac{n}{2^h}$. Thus, the total number of swaps $S(n)$ satisfies:
$$S(n) \le \sum_{h=1}^{H} \frac{n' + 1}{2^{h+1}} \cdot h \le n \sum_{h=1}^{H} \frac{h}{2^h} < n \sum_{h=0}^{\infty} \frac{h}{2^h}$$

We evaluate the convergent infinite series $\sum_{h=0}^{\infty} h x^h$ for $|x| < 1$:
- Recall the geometric series identity for $|x| < 1$:
  $$\sum_{h=0}^{\infty} x^h = \frac{1}{1 - x}$$
- Differentiate both sides with respect to $x$ and multiply through by $x$:
  $$\sum_{h=1}^{\infty} h x^{h-1} = \frac{1}{(1 - x)^2} \implies \sum_{h=0}^{\infty} h x^h = \frac{x}{(1 - x)^2}$$
- Substitute $x = \frac{1}{2}$:
  $$\sum_{h=0}^{\infty} \frac{h}{2^h} = \frac{1/2}{(1 - 1/2)^2} = \frac{1/2}{1/4} = 2$$

Substituting $\sum_{h=0}^{\infty} h / 2^h = 2$ back into the upper bound (using $n' + 1 \le 2n$):
$$S(n) \le \frac{n' + 1}{2} \sum_{h=1}^{H} \frac{h}{2^h} < \frac{2n}{2} \cdot 2 = 2n$$
*(Even more tightly, evaluating the finite sum on a perfect tree $n = 2^{H+1} - 1$ yields the exact maximum swap bound $S_{\max}(n) = n - H - 1 = n - \lfloor \log_2(n + 1) \rfloor < n$, and at most $2n - 2\lfloor \log_2(n + 1) \rfloor$ key comparisons!)*

Combining $T_{\text{Floyd}}(n) = \Omega(n)$ and $T_{\text{Floyd}}(n) = O(n)$ proves **$T_{\text{Floyd}}(n) = \Theta(n)$**. $\blacksquare$

---

### 2. Proof that Top-Down Heap Construction Requires $\Theta(n \log n)$ Worst-Case Time

- **Upper Bound $O(n \log n)$:** The $i$-th insertion ($0 \le i \le n - 1$) invokes `_sift_up` from depth $d(i) = \lfloor \log_2(i + 1) \rfloor \le \lfloor \log_2 n \rfloor$, bounding total runtime to $\sum_{i=0}^{n-1} O(\log n) = O(n \log n)$.
- **Worst-Case Lower Bound $\Omega(n \log n)$:**  
  Consider building a **Min-Heap** by inserting the strictly decreasing sequence:
  $$A = [n,\; n - 1,\; n - 2,\; \dots,\; 2,\; 1]$$
  When the $i$-th element $A[i] = n - i$ is appended at 0-based index $i$, every element already present in the heap belongs to $\{n, n - 1, \dots, n - i + 1\}$, so every ancestor is **strictly greater** than $n - i$.
  Consequently, `_sift_up(i)` swaps $n - i$ across **every single edge** from depth $d(i) = \lfloor \log_2(i + 1) \rfloor$ all the way up to index `0`!

  Summing the exact swap count across all $n$ insertions and retaining only the second half of the sum ($i$ from $\lceil n / 2 \rceil$ to $n - 1$, where $i + 1 > n / 2 \implies \lfloor \log_2(i + 1) \rfloor \ge \lfloor \log_2 n \rfloor - 1$):
  $$W(n) = \sum_{i=0}^{n-1} \lfloor \log_2(i + 1) \rfloor \ge \sum_{i=\lceil n/2 \rceil}^{n-1} (\lfloor \log_2 n \rfloor - 1) = \left\lfloor \frac{n}{2} \right\rfloor (\lfloor \log_2 n \rfloor - 1) = \Omega(n \log n)$$

Combining $O(n \log n)$ and $\Omega(n \log n)$ establishes that Top-Down heap construction has tight worst-case complexity **$\Theta(n \log n)$**. $\blacksquare$

</details>

---

## Problem T3. Phase-by-Phase Trace of In-Place Heap Sort & Proof of Instability

### Problem Statement
1. Execute a complete phase-by-phase trace of **In-Place Heap Sort** to sort the following 8-element array in ascending order:
   $$\text{arr} = [12,\; 7,\; 19,\; 3,\; 25,\; 14,\; 8,\; 15]$$
   Show every step `i` of **Phase 1 (Build Max-Heap)** and both the `swap(0, end)` state and `_sift_down_max(0, end)` state (explicitly marking `[Active Max-Heap Prefix | Sorted Suffix]`) for every iteration `end` of **Phase 2**.
2. State the formal definition of **sorting stability** and prove that **Heap Sort is unstable** using a minimal **3-element labeled counterexample**. Explain the structural root cause of this instability.

<details>
<summary><strong>Detailed Solution</strong></summary>

### 1. Complete Phase-by-Phase Execution Trace ($n = 8$)

#### Phase 1: Build Max-Heap In-Place (`i` from `(8 // 2) - 1 = 3` down to `0`)
Initial Array: `[12, 7, 19, 3, 25, 14, 8, 15]`

- **`i = 3`** (`arr[3] = 3`, left child `arr[7] = 15`): `15 > 3` $\to$ swap `3 <-> 15`:  
  $\implies$ `[12, 7, 19, 15, 25, 14, 8, 3]`
- **`i = 2`** (`arr[2] = 19`, children `arr[5] = 14`, `arr[6] = 8`): `19 >= max(14, 8)` $\to$ no swap:  
  $\implies$ `[12, 7, 19, 15, 25, 14, 8, 3]`
- **`i = 1`** (`arr[1] = 7`, children `arr[3] = 15`, `arr[4] = 25`): larger child is `25` (`idx=4`) $\to$ swap `7 <-> 25` (`idx=4` is a leaf):  
  $\implies$ `[12, 25, 19, 15, 7, 14, 8, 3]`
- **`i = 0`** (`arr[0] = 12`, children `arr[1] = 25`, `arr[2] = 19`): swap `12 <-> 25` (to `idx=1`); at `idx=1`, children `arr[3] = 15`, `arr[4] = 7` $\to$ swap `12 <-> 15` (to `idx=3`); at `idx=3`, left child `arr[7] = 3 <= 12` $\to$ stop:  
  $\implies$ **Max-Heap Built:** `[25, 15, 19, 12, 7, 14, 8, 3]`

#### Phase 2: Repeated Maximum Extraction (`end` from `7` down to `1`)

| Iteration `end` | Step 1: Swap `arr[0] <-> arr[end]` (`[Heap \| Sorted]`) | Step 2: `_sift_down_max(0, end)` on Prefix `[0 .. end-1]` |
|:---:|:---|:---|
| `end = 7` | `[3, 15, 19, 12, 7, 14, 8 \| 25]` | `3 <-> 19` (`idx 2`), then `3 <-> 14` (`idx 5`) $\to$ `[19, 15, 14, 12, 7, 3, 8 \| 25]` |
| `end = 6` | `[8, 15, 14, 12, 7, 3 \| 19, 25]` | `8 <-> 15` (`idx 1`), then `8 <-> 12` (`idx 3`) $\to$ `[15, 12, 14, 8, 7, 3 \| 19, 25]` |
| `end = 5` | `[3, 12, 14, 8, 7 \| 15, 19, 25]` | `3 <-> 14` (`idx 2`, leaf within `[0..4]`) $\to$ `[14, 12, 3, 8, 7 \| 15, 19, 25]` |
| `end = 4` | `[7, 12, 3, 8 \| 14, 15, 19, 25]` | `7 <-> 12` (`idx 1`), then `7 <-> 8` (`idx 3`) $\to$ `[12, 8, 3, 7 \| 14, 15, 19, 25]` |
| `end = 3` | `[7, 8, 3 \| 12, 14, 15, 19, 25]` | `7 <-> 8` (`idx 1`) $\to$ `[8, 7, 3 \| 12, 14, 15, 19, 25]` |
| `end = 2` | `[3, 7 \| 8, 12, 14, 15, 19, 25]` | `3 <-> 7` (`idx 1`) $\to$ `[7, 3 \| 8, 12, 14, 15, 19, 25]` |
| `end = 1` | `[3 \| 7, 8, 12, 14, 15, 19, 25]` | Prefix of size 1 is trivially valid $\to$ **Done!** |

**Final Sorted Array:** `[3, 7, 8, 12, 14, 15, 19, 25]`.

---

### 2. Formal Proof of Heap Sort Instability (3-Element Counterexample)

#### Definition of Sorting Stability
A sorting algorithm is **stable** if for every pair of records $x, y$ with equal sort keys ($\text{key}(x) = \text{key}(y)$) such that $x$ precedes $y$ in the input array ($\text{idx}_{\text{in}}(x) < \text{idx}_{\text{in}}(y)$), $x$ continues to precede $y$ in the output array ($\text{idx}_{\text{out}}(x) < \text{idx}_{\text{out}}(y)$).

#### Minimal 3-Element Counterexample
Consider sorting 3 labeled records solely by their numeric key:
$$\text{arr} = [(2, \text{'A'}),\; (2, \text{'B'}),\; (1, \text{'C'})]$$
Initially, `(2, 'A')` at index `0` precedes `(2, 'B')` at index `1`.

1. **Phase 1 (Build Max-Heap):** Only internal node `i = 0` (`key = 2`) is inspected. Its children have keys `2` and `1`; neither is strictly greater than `2`, so the array is already a valid Max-Heap:
   $$[(2, \text{'A'}),\; (2, \text{'B'}),\; (1, \text{'C'})]$$
2. **Phase 2 — Iteration `end = 2`:**
   - Swap root `arr[0]` with `arr[2]`: record **`(2, 'A')` is hurled directly to index `2` (behind `(2, 'B')`)**:
     $$[(1, \text{'C'}),\; (2, \text{'B'}) \;\Big|\; (2, \text{'A'})]$$
   - Run `_sift_down_max(0, 2)` on prefix `[(1, 'C'), (2, 'B')]`: left child `arr[1]` has key `2 > 1` $\to$ swap `(1, 'C') <-> (2, 'B')`:
     $$[(2, \text{'B'}),\; (1, \text{'C'}) \;\Big|\; (2, \text{'A'})]$$
3. **Phase 2 — Iteration `end = 1`:**
   - Swap `arr[0]` with `arr[1]`:
     $$[(1, \text{'C'}) \;\Big|\; (2, \text{'B'}),\; (2, \text{'A'})]$$

**Final Output:** `[(1, 'C'), (2, 'B'), (2, 'A')]`. The relative order of `(2, 'A')` and `(2, 'B')` has been **inverted**, proving Heap Sort is unstable. $\blacksquare$

#### Structural Root Cause
Phase 2's long-distance `arr[0] <-> arr[end]` swaps and parent-child `i <-> 2i + 1` jumps move elements across non-adjacent array slots in unrelated tree branches, destroying relative arrival positions among equal keys. *(Restoring stability requires augmenting each key with its original index `(key, orig_idx)`, sacrificing Heap Sort's signature $O(1)$ space advantage for $\Theta(n)$ auxiliary memory).*

</details>

---

## Problem T4. Designing an Indexed Priority Queue in $O(\log n)$ vs. Lazy Deletion in Python `heapq`

### Problem Statement
In graph optimization algorithms (Dijkstra, Prim) and real-time financial Limit Order Books, the priority associated with an existing identifier `key` must frequently be updated (`decrease_key` / `update_priority`) or canceled outright (`remove(order_id)`). Python's standard `heapq` module operates on a raw `list`, making arbitrary key lookup and removal $O(n)$.

1. Specify the internal data architecture of an **Indexed Min-Priority Queue (`IndexedMinPQ`)** that supports `insert`, `extract_min`, `update_priority(key, new_p)`, and arbitrary `remove(key)` in worst-case **$O(\log n)$** time alongside $O(1)$ `get_priority(key)`. State the synchronization invariant linking the heap array and the position map.
2. Contrast `IndexedMinPQ` against **Lazy Deletion** on `heapq` across four engineering dimensions: asymptotic runtime on Dijkstra's algorithm, peak memory consumption on dense graphs ($|E| = \Theta(|V|^2)$), CPython execution constant factors, and Out-Of-Memory (OOM) hazards in 24/7 streaming services.

<details>
<summary><strong>Detailed Solution</strong></summary>

### 1. Data Architecture of `IndexedMinPQ`

The $O(n)$ bottleneck of mutating an arbitrary `key` in a standard Binary Heap arises because **we do not know which array slot `idx` currently holds `key`**. `IndexedMinPQ` eliminates linear scanning by coupling two synchronized structures:

1. **Dynamic Heap Array `_heap: list[tuple[float, Key]]`:** Stores `(priority, key)` entries obeying the 0-based Min-Heap property on `priority`.
2. **Position Hash Map `_pos: dict[Key, int]`:** Maps every active `key` to its exact current index `idx` inside `_heap`.

#### Core Synchronization Invariant
$$\forall \text{key} \in \text{\_pos}:\quad 0 \le \text{\_pos}[\text{key}] < |\text{\_heap}| \quad \text{and} \quad \text{\_heap}[\text{\_pos}[\text{key}]][1] == \text{key}$$

To preserve this invariant across every heap mutation, **all** element exchanges inside `_heap` are funneled through a single atomic helper `_swap(i, j)`:
```python
def _swap(self, i: int, j: int) -> None:
    self._heap[i], self._heap[j] = self._heap[j], self._heap[i]
    self._pos[self._heap[i][1]] = i
    self._pos[self._heap[j][1]] = j
```

With $O(1)$ index lookup via `idx = self._pos[key]`:
- **`update_priority(key, new_p)`:** Overwrite `self._heap[idx] = (new_p, key)`. If `new_p < old_p`, invoke `_sift_up(idx)`; if `new_p > old_p`, invoke `_sift_down(idx)` $\implies O(\log n)$.
- **`remove(key)`:** Look up `idx = self._pos[key]`. Swap `idx` with `last_idx = len(_heap) - 1` via `_swap`, pop the tail of `_heap`, delete `key` from `_pos`, and if `idx < len(_heap)`, restore order via `_sift_up(idx)` / `_sift_down(idx)` $\implies O(\log n)$!

---

### 2. Engineering Trade-Off Matrix: `IndexedMinPQ` vs. `heapq` + Lazy Deletion

Under **Lazy Deletion**, an auxiliary dictionary `active_p: dict[Key, float]` records each key's latest valid priority (or marks it deleted). Instead of mutating old heap entries, updates simply `heappush` a fresh `(new_p, key)` tuple, leaving obsolete entries as "stale ghosts" that are discarded lazily upon `heappop` whenever `p != active_p.get(key)`.

| Dimension | `IndexedMinPQ` (Eager In-Place Mutation) | `heapq` + Lazy Deletion |
|:---|:---|:---|
| **Max Heap Size in Dijkstra on $G = (V, E)$** | Strictly bounded by **$\le |V|$** (at most one entry per vertex). | Can grow up to **$|E|$** entries ($\Theta(|V|^2)$ on dense graphs!). |
| **Peak RAM Footprint** | **$O(|V|)$** — minimal and deterministic. | **$O(|E|)$** worst-case due to accumulated stale tuples. |
| **Asymptotic Time in Dijkstra** | $O((|V| + |E|) \log |V|)$. | $O((|V| + |E|) \log |E|) = O((|V| + |E|) \log |V|)$ (since $\log |E| \le 2 \log |V|$ on simple graphs). |
| **CPython Constant-Factor Speed** | $2\times$–$4\times$ slower on sparse graphs because `_sift_up`/`_sift_down` and `dict` updates execute in Python bytecode. | **Very fast on sparse/medium graphs** because `heappush`/`heappop` run inside C-compiled `_heapq`. |
| **24/7 Unbounded Daemons (Limit Order Books)** | **Memory-Safe:** Canceled orders are immediately purged in $O(\log n)$ time. | **Severe OOM Leak Risk:** Millions of canceled out-of-the-money limit orders sit deep near the leaves and *never* reach `heap[0]` to be lazily popped! |

**Architectural Takeaway:** For one-shot graph algorithms on sparse networks in Python, `heapq` with Lazy Deletion wins on simplicity and C-level speed. For memory-constrained dense graphs or long-running production engines (exchange order books, task schedulers), **`IndexedMinPQ`** (or Lazy Deletion paired with **periodic $O(n)$ garbage-collection `heapify` compaction** whenever `stale_count > active_count`) is essential.

</details>

---

## Problem T5. Architectural Trade-Offs for Streaming Top-$K$ over $N = 10^9$ Financial Transactions

### Problem Statement
A national payment switch processes a continuous stream of $N = 10^9$ financial transactions per day (each Python transaction record occupying $\approx 128\text{ bytes}$). Risk compliance requires a live monitoring service capable of reporting the **$K = 100$ highest-value transactions seen so far** at any millisecond.

Perform a quantitative engineering evaluation (asymptotic & expected runtime, physical RAM footprint, query latency, and algorithmic correctness) across four candidate designs:
1. **Design A:** Buffer all transactions in a list and run `sort(reverse=True)[:K]` (Batch Sorting).
2. **Design B:** Buffer all $N$ transactions in an array, run Floyd's $O(N)$ Max-Heap `heapify`, and call `pop()` $K$ times.
3. **Design C:** Maintain a **Bounded Max-Heap of capacity $K = 100$** over the stream.
4. **Design D:** Maintain a **Bounded Min-Heap of capacity $K = 100$** over the stream using `heap[0]` as a gatekeeper threshold.

<details>
<summary><strong>Detailed Solution</strong></summary>

### 1. Quantitative Architectural Comparison

| Candidate Architecture | Processing Time | Physical RAM ($N = 10^9, K = 100$) | Real-Time Query Latency | Verdict |
|:---|:---:|:---:|:---:|:---|
| **A. Full Batch Sort (`Timsort`)** | $\Theta(N \log N)$ ($\approx 3 \times 10^{10}$ comparisons) | $O(N) \approx 10^9 \times 128\text{ B} \approx \mathbf{128\text{ GB}}$ (+ 8 GB pointer array) | Offline only (or $O(N \log N)$ per query) | **Infeasible (OOM & High Latency):** Exhausts single-node RAM and cannot serve sub-millisecond streaming queries. |
| **B. Full Max-Heap + $K$ `pop`s** | $\Theta(N + K \log N)$ ($\approx 10^9 + 3000$ ops) | $O(N) \approx \mathbf{136\text{ GB}}$ RAM | End-of-stream offline batch only | **Infeasible for Streams:** Asymptotically fast for static in-memory arrays when $K \ll N$, but requires materializing all $10^9$ objects in RAM first. |
| **C. Bounded Max-Heap of size $K$** | $O(N \log K)$ | $O(K) \approx 13\text{ KB}$ | — | **ALGORITHMICALLY BROKEN!** A Max-Heap places the *maximum* at `heap[0]`; evicting `heap[0]` discards the largest transaction (or if evicting when `x < heap[0]`, computes the **Bottom-$K$ smallest** transactions!). |
| **D. Bounded Min-Heap of size $K$** | Worst-case: $O(N \log K)$<br>Random stream: **$O(N + K \log K \ln N)$** | **$O(K) \approx \mathbf{13\text{ KB}}$** (fits entirely inside **CPU L1 Cache**!) | **$O(K \log K)$** ($\approx 700$ ops, $< 5\,\mu\text{s}$) | **PRODUCTION OPTIMAL:** Industry-standard streaming Top-$K$ architecture. |

---

### 2. Average-Case Gatekeeper Analysis of Design D

In Design D, `min_heap[0]` holds the **smallest among the current 100 largest transactions** (the *gatekeeper threshold*):
```python
if len(min_heap) < K:
    heapq.heappush(min_heap, entry)
elif entry[0] > min_heap[0][0]:          # O(1) gatekeeper check!
    heapq.heapreplace(min_heap, entry)  # O(log K) <= 7 steps!
```
- **Worst-Case Regime** (monotonically increasing stream where every transaction sets a new record): Every item triggers `heapreplace`, costing $\log_2 100 \approx 6.64$ levels per event ($\approx 6.64 \times 10^9$ operations) while still consuming only **$13\text{ KB}$ of RAM**.
- **Expected Regime under Independent Identically Distributed (i.i.d.) Stream Arrivals:** The probability that the $t$-th transaction ($t > K$) ranks among the Top-$K$ of the first $t$ transactions is exactly $\frac{K}{t}$!
  By linearity of expectation, the expected number of heap mutations across all $N = 10^9$ transactions is:
  $$\mathbb{E}[\text{Replacements}] = \sum_{t=K+1}^{N} \frac{K}{t} = K (H_N - H_K) \approx K \ln\left(\frac{N}{K}\right) = 100 \times \ln(10^7) \approx 100 \times 16.12 \approx \mathbf{1,612\text{ heap updates!}}$$
  Thus, for **over 99.9998%** of all $10^9$ incoming transactions ($999,998,288$ events), the engine executes a **single $O(1)$ L1-cached float comparison `entry[0] > min_heap[0][0]`** and immediately moves on without mutating the heap at all!

</details>

---

---

# Part 3: Core Data Structures & ADT Operations

This section builds foundational mastery by implementing core Priority Queue and Heap algorithms **completely from scratch without importing `heapq`**, cementing 0-based array index arithmetic, up/down heap bubbling, linear-time bottom-up construction, and bidirectional index mapping.

---

## Problem C01. Design Binary Min-Heap & Max-Heap from Scratch

- **Difficulty:** 🟡 Medium (Core Foundation)
- **Platform:** GeeksforGeeks
- **Practice Links:**
  - [GeeksforGeeks – Operations on Binary Min Heap](https://www.geeksforgeeks.org/problems/operations-on-binary-min-heap/1)
  - [GeeksforGeeks – Building Heap from Array](https://www.geeksforgeeks.org/problems/building-heap-from-array/1)

### Problem Description
Implement two generic 0-based array-backed classes `BinaryMinHeap` and `BinaryMaxHeap` from scratch (without using Python's `heapq` module) supporting the following operations:
1. `__init__(items=None)`: When an iterable `items` is supplied, construct a valid heap in-place using **Floyd's Bottom-Up `heapify`** in **$O(n)$** time.
2. `push(val)`: Insert `val` into the heap in $O(\log n)$ time.
3. `pop()`: Remove and return the extremal root element (`min` or `max`) in $O(\log n)$ time; raise `IndexError` if empty.
4. `peek()`: Return the root element in $O(1)$ time without modifying the heap.
5. `delete_at(idx)`: Delete the element at an arbitrary 0-based index `idx` ($0 \le \text{idx} < n$) and restore the heap invariant in **$O(\log n)$** time.

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Design Analysis
- Both classes share 0-based index arithmetic: `parent = (i - 1) // 2`, `left = 2 * i + 1`, `right = 2 * i + 2`.
- In `delete_at(idx)`: if `idx == len(_data) - 1`, popping the tail takes $O(1)$ with no sifting required. Otherwise, overwrite `_data[idx] = _data.pop()` and **test both directions**: if the replacement element violates heap order against its parent, invoke `_sift_up(idx)`; otherwise invoke `_sift_down(idx)`.

```python
from typing import Generic, Iterable, Optional, TypeVar

T = TypeVar("T")


class BinaryMinHeap(Generic[T]):
    """0-based array-backed Binary Min-Heap implemented from scratch."""

    def __init__(self, items: Optional[Iterable[T]] = None) -> None:
        self._data: list[T] = list(items) if items is not None else []
        if len(self._data) > 1:
            self.heapify()

    def __len__(self) -> int:
        return len(self._data)

    def is_empty(self) -> bool:
        return len(self._data) == 0

    def peek(self) -> T:
        if not self._data:
            raise IndexError("peek from an empty BinaryMinHeap")
        return self._data[0]

    def push(self, val: T) -> None:
        self._data.append(val)
        self._sift_up(len(self._data) - 1)

    def pop(self) -> T:
        if not self._data:
            raise IndexError("pop from an empty BinaryMinHeap")
        min_val = self._data[0]
        last_val = self._data.pop()
        if self._data:
            self._data[0] = last_val
            self._sift_down(0)
        return min_val

    def delete_at(self, idx: int) -> T:
        """Delete element at arbitrary 0-based index idx in O(log n) time."""
        n = len(self._data)
        if idx < 0 or idx >= n:
            raise IndexError("Index out of bounds for BinaryMinHeap")
        removed = self._data[idx]
        last_val = self._data.pop()
        if idx < n - 1:
            self._data[idx] = last_val
            parent = (idx - 1) // 2
            if idx > 0 and self._data[idx] < self._data[parent]:
                self._sift_up(idx)
            else:
                self._sift_down(idx)
        return removed

    def heapify(self) -> None:
        """Floyd's bottom-up Min-Heap construction in O(n) linear time."""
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


class BinaryMaxHeap(Generic[T]):
    """0-based array-backed Binary Max-Heap implemented from scratch."""

    def __init__(self, items: Optional[Iterable[T]] = None) -> None:
        self._data: list[T] = list(items) if items is not None else []
        if len(self._data) > 1:
            self.heapify()

    def __len__(self) -> int:
        return len(self._data)

    def is_empty(self) -> bool:
        return len(self._data) == 0

    def peek(self) -> T:
        if not self._data:
            raise IndexError("peek from an empty BinaryMaxHeap")
        return self._data[0]

    def push(self, val: T) -> None:
        self._data.append(val)
        self._sift_up(len(self._data) - 1)

    def pop(self) -> T:
        if not self._data:
            raise IndexError("pop from an empty BinaryMaxHeap")
        max_val = self._data[0]
        last_val = self._data.pop()
        if self._data:
            self._data[0] = last_val
            self._sift_down(0)
        return max_val

    def delete_at(self, idx: int) -> T:
        """Delete element at arbitrary 0-based index idx in O(log n) time."""
        n = len(self._data)
        if idx < 0 or idx >= n:
            raise IndexError("Index out of bounds for BinaryMaxHeap")
        removed = self._data[idx]
        last_val = self._data.pop()
        if idx < n - 1:
            self._data[idx] = last_val
            parent = (idx - 1) // 2
            if idx > 0 and self._data[idx] > self._data[parent]:
                self._sift_up(idx)
            else:
                self._sift_down(idx)
        return removed

    def heapify(self) -> None:
        """Floyd's bottom-up Max-Heap construction in O(n) linear time."""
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
```

- **Time Complexity:** `peek`: $O(1)$; `push`, `pop`, `delete_at`: $O(\log n)$; `heapify` / bulk initialization: $\Theta(n)$.
- **Auxiliary Space:** $O(1)$ beyond the backing `_data` list.

</details>

---

## Problem C02. In-Place Heap Sort Implementation

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 912 | GfG: Heap Sort
- **Practice Links:**
  - [LeetCode #912 – Sort an Array](https://leetcode.com/problems/sort-an-array/)
  - [GeeksforGeeks – Heap Sort](https://www.geeksforgeeks.org/problems/heap-sort/1)

### Problem Description
Given an integer array `nums` of length $n$, sort the array in **ascending order** in-place using **Heap Sort**, guaranteeing worst-case $O(n \log n)$ runtime and strictly **$O(1)$ auxiliary space** (using iterative sifting with zero recursion stack frames).

**Example:**
```text
Input:  nums = [5, 1, 1, 2, 0, 0, -4, 9]
Output: [-4, 0, 0, 1, 1, 2, 5, 9]
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
1. **Iterative `_sift_down_max(nums, start, end)`:** Operates strictly within the active prefix `[0, end)` using a `while` loop so auxiliary call-stack space is $O(1)$.
2. **Phase 1 ($O(n)$):** Build a Max-Heap bottom-up across `i = (n // 2) - 1` down to `0`.
3. **Phase 2 ($O(n \log n)$):** For `end` from `n - 1` down to `1`, swap `nums[0]` (the largest remaining item) into its final sorted slot `nums[end]`, then restore the Max-Heap property on `[0, end)`.

```python
def _sift_down_max(nums: list[int], start: int, end: int) -> None:
    """Iterative Max-Heap sift-down on slice nums[0 .. end - 1] in O(1) space."""
    root = start
    while True:
        left = 2 * root + 1
        if left >= end:
            break
        largest = left
        right = left + 1
        if right < end and nums[right] > nums[left]:
            largest = right
        if nums[largest] > nums[root]:
            nums[root], nums[largest] = nums[largest], nums[root]
            root = largest
        else:
            break


def heapSort(nums: list[int]) -> list[int]:
    """Sort nums ascending in-place in O(n log n) worst-case time and O(1) extra space."""
    n = len(nums)
    if n <= 1:
        return nums

    # Phase 1: Floyd's bottom-up Max-Heap construction in O(n)
    for i in range((n // 2) - 1, -1, -1):
        _sift_down_max(nums, i, n)

    # Phase 2: Repeated maximum extraction in O(n log n)
    for end in range(n - 1, 0, -1):
        nums[0], nums[end] = nums[end], nums[0]
        _sift_down_max(nums, 0, end)

    return nums
```

- **Time Complexity:** $T(n) = O(n) + \sum_{k=1}^{n-1} O(\log k) = O(n \log n)$ guaranteed in best, average, and worst cases (for distinct keys, $\Theta(n \log n)$).
- **Auxiliary Space:** Strictly $S(n) = O(1)$ (no auxiliary buffers, no recursion stack).

</details>

---

## Problem C03. Indexed Priority Queue with $O(\log n)$ `update_priority` and `remove(key)`

- **Difficulty:** 🟡 Medium / 🔴 Hard
- **Platform:** Systems ADT Design / GeeksforGeeks
- **Practice Link:** [GeeksforGeeks – Indexed Priority Queue with Implementation](https://www.geeksforgeeks.org/indexed-priority-queue-with-implementation/)

### Problem Description
Design an `IndexedMinPQ` class managing unique hashable identifiers `key` (such as graph vertex IDs or stock exchange `order_id`s) paired with numeric priorities `priority`, supporting:
1. `push_or_update(key, priority)`: Insert `key` with `priority`, or update its priority if already present ($O(\log n)$).
2. `peek() -> tuple[Any, float]`: Return `(key, priority)` with the minimum priority ($O(1)$).
3. `pop() -> tuple[Any, float]`: Remove and return `(key, priority)` with the minimum priority ($O(\log n)$).
4. `update_priority(key, new_priority)`: Increase or decrease the priority of an existing `key` in $O(\log n)$ time.
5. `remove(key) -> float`: Directly delete any arbitrary `key` from the queue and return its former priority in **$O(\log n)$** time.
6. `get_priority(key) -> float` and `__contains__(key) -> bool` in **$O(1)$** expected time.

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Design Analysis
- Maintain `_heap: list[tuple[float, Any]]` storing `(priority, key)` and `_pos: dict[Any, int]` mapping each `key` to its live index `idx` inside `_heap`.
- Route every element exchange through `_swap(i, j)` so `_pos` never drifts out of sync with `_heap`.
- In `remove(key)`, swap `idx` with `last_idx = len(_heap) - 1`, pop the tail, and delete `key` from `_pos`. If `idx < len(_heap)` (meaning the removed key was not already at the tail), call both `_sift_up(idx)` and `_sift_down(idx)` (at most one will perform swaps) to handle both upward and downward order restoration cleanly.

```python
from typing import Any


class IndexedMinPQ:
    """Indexed Min-Priority Queue supporting O(log n) priority updates and arbitrary key removal."""

    def __init__(self) -> None:
        self._heap: list[tuple[float, Any]] = []
        self._pos: dict[Any, int] = {}

    def __len__(self) -> int:
        return len(self._heap)

    def __contains__(self, key: Any) -> bool:
        return key in self._pos

    def is_empty(self) -> bool:
        return len(self._heap) == 0

    def get_priority(self, key: Any) -> float:
        if key not in self._pos:
            raise KeyError(f"Key {key!r} not found in IndexedMinPQ")
        return self._heap[self._pos[key]][0]

    def peek(self) -> tuple[Any, float]:
        if not self._heap:
            raise IndexError("peek from an empty IndexedMinPQ")
        priority, key = self._heap[0]
        return key, priority

    def push_or_update(self, key: Any, priority: float) -> None:
        if key in self._pos:
            self.update_priority(key, priority)
            return
        idx = len(self._heap)
        self._heap.append((priority, key))
        self._pos[key] = idx
        self._sift_up(idx)

    def update_priority(self, key: Any, new_priority: float) -> None:
        if key not in self._pos:
            raise KeyError(f"Key {key!r} not found in IndexedMinPQ")
        idx = self._pos[key]
        old_priority, _ = self._heap[idx]
        self._heap[idx] = (new_priority, key)
        if new_priority < old_priority:
            self._sift_up(idx)
        elif new_priority > old_priority:
            self._sift_down(idx)

    def pop(self) -> tuple[Any, float]:
        if not self._heap:
            raise IndexError("pop from an empty IndexedMinPQ")
        min_priority, min_key = self._heap[0]
        self.remove(min_key)
        return min_key, min_priority

    def remove(self, key: Any) -> float:
        """Delete an arbitrary key from the priority queue in O(log n) time."""
        if key not in self._pos:
            raise KeyError(f"Key {key!r} not found in IndexedMinPQ")
        idx = self._pos[key]
        last_idx = len(self._heap) - 1
        removed_priority, _ = self._heap[idx]

        if idx != last_idx:
            self._swap(idx, last_idx)

        self._heap.pop()
        del self._pos[key]

        if idx < len(self._heap):
            self._sift_up(idx)
            self._sift_down(idx)

        return removed_priority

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
            left = 2 * idx + 1
            right = 2 * idx + 2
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

- **Time Complexity:**
  - `peek`, `__contains__`, `get_priority`, `__len__`: $O(1)$ expected.
  - `push_or_update`, `update_priority`, `remove`, `pop`: $O(\log n)$ worst-case.
- **Space Complexity:** $O(n)$ strictly proportional to the number of active keys (zero stale tombstones).

</details>

---

---

# Part 4: Coding Practice – Easy Level

## Problem 01. Kth Largest Element in a Stream

- **Difficulty:** 🟢 Easy
- **Problem ID:** LeetCode 703 | GfG: Kth largest element in a stream
- **Practice Links:** [LeetCode #703](https://leetcode.com/problems/kth-largest-element-in-a-stream/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/kth-largest-element-in-a-stream2220/1)

### Problem Description
Design a class `KthLargest` that continuously tracks the **$k$-th highest test score** across a live admissions stream:
- `KthLargest(k: int, nums: list[int])`: Initialize the object with integer `k` and the initial stream of scores `nums` (which may contain fewer than, equal to, or more than `k` elements; it is guaranteed that at least `k` elements exist whenever `add` is queried).
- `add(val: int) -> int`: Append the new test score `val` to the stream and return the element representing the $k$-th largest score seen so far.

**Example:**
```text
Input: k = 3, nums = [4, 5, 8, 2]
add(3)  -> 4   (Current Top 3: [8, 5, 4])
add(5)  -> 5   (Current Top 3: [8, 5, 5])
add(10) -> 5   (Current Top 3: [10, 8, 5])
add(9)  -> 8   (Current Top 3: [10, 9, 8])
add(4)  -> 8   (Current Top 3: [10, 9, 8])
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
Maintain a **Min-Heap bounded to capacity $k$** holding the $k$ largest scores seen so far:
- In `__init__`: Heapify `nums` in $O(n)$ time and pop excess smallest items until `len(min_heap) <= k`.
- In `add(val)`:
  - If `len(min_heap) < k`, push `val`.
  - Otherwise, if `val > min_heap[0]`, evict the smallest member of the Top-$k$ and insert `val` in one step via `heapq.heapreplace(min_heap, val)`.
  - If `val <= min_heap[0]`, ignore `val` in $O(1)$ time!
- The root `min_heap[0]` always equals the $k$-th largest element.

```python
import heapq


class KthLargest:
    def __init__(self, k: int, nums: list[int]) -> None:
        self.k = k
        self.min_heap = list(nums)
        heapq.heapify(self.min_heap)
        while len(self.min_heap) > k:
            heapq.heappop(self.min_heap)

    def add(self, val: int) -> int:
        if len(self.min_heap) < self.k:
            heapq.heappush(self.min_heap, val)
        elif val > self.min_heap[0]:
            heapq.heapreplace(self.min_heap, val)
        return self.min_heap[0]
```

- **Time Complexity:** Initialization takes $O(n + \max(0, n - k)\log n)$; each `add(val)` call takes $O(\log k)$ worst-case time and $O(1)$ when `val <= min_heap[0]`.
- **Auxiliary Space:** $O(k)$ steady-state memory.

</details>

---

## Problem 02. Last Stone Weight

- **Difficulty:** 🟢 Easy
- **Problem ID:** LeetCode 1046 | GfG: Last Stone Weight
- **Practice Links:** [LeetCode #1046](https://leetcode.com/problems/last-stone-weight/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/last-stone-weight/1)

### Problem Description
You are given an array of positive integers `stones` where `stones[i]` is the weight of the $i$-th stone. On each turn, choose the **heaviest two stones** (with weights $x$ and $y$ where $x \le y$) and smash them together:
- If $x == y$, both stones are completely destroyed.
- If $x \ne y$, the stone of weight $x$ is destroyed, and the stone of weight $y$ is reduced to weight $y - x$ and placed back into the pile.

Repeat until at most one stone remains. Return the weight of the last remaining stone (or `0` if none remain).

**Example:**
```text
Input:  stones = [2, 7, 4, 1, 8, 1]
Output: 1
Explanation: Smash (8, 7) -> 1 => [2, 4, 1, 1, 1]; smash (4, 2) -> 2 => [2, 1, 1, 1];
             smash (2, 1) -> 1 => [1, 1, 1]; smash (1, 1) -> destroyed => [1] left.
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
Simulate a Max-Heap over Python's Min-Heap `heapq` by negating all weights `max_heap = [-s for s in stones]` and calling `heapq.heapify(max_heap)` in $O(n)$ time. Each iteration pops the two heaviest stones `y = -heappop(max_heap)` and `x = -heappop(max_heap)`; whenever `y != x`, push `-(y - x)` back into `max_heap`.

```python
import heapq


def lastStoneWeight(stones: list[int]) -> int:
    max_heap = [-s for s in stones]
    heapq.heapify(max_heap)

    while len(max_heap) > 1:
        y = -heapq.heappop(max_heap)  # Heaviest stone
        x = -heapq.heappop(max_heap)  # Second-heaviest stone
        if y != x:
            heapq.heappush(max_heap, -(y - x))

    return -max_heap[0] if max_heap else 0
```

- **Time Complexity:** $T(n) = O(n \log n)$ ($O(n)$ `heapify` plus at most $n - 1$ smash rounds costing $O(\log n)$ each).
- **Auxiliary Space:** $S(n) = O(n)$ for the negated heap list (or $O(1)$ if negating `stones` in-place).

</details>

---

## Problem 03. Relative Ranks

- **Difficulty:** 🟢 Easy
- **Problem ID:** LeetCode 506 | GfG: Relative Ranks
- **Practice Links:** [LeetCode #506](https://leetcode.com/problems/relative-ranks/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/relative-ranks/)

### Problem Description
You are given an integer array `score` of size $n$ containing **unique** scores of $n$ athletes, where `score[i]` is the score of the $i$-th athlete. Return a string array `answer` of size $n$ assigning each athlete's placement from highest score to lowest:
- 1st place: `"Gold Medal"`
- 2nd place: `"Silver Medal"`
- 3rd place: `"Bronze Medal"`
- $r$-th place ($r \ge 4$): their 1-based rank string `str(r)` (e.g., `"4"`, `"5"`, ...).

**Example:**
```text
Input:  score = [10, 3, 8, 9, 4]
Output: ["Gold Medal", "5", "Bronze Medal", "Silver Medal", "4"]
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
Pair each negated score with its original array index `(-s, idx)` and run `heapq.heapify` in $O(n)$ time to build a Max-Heap. Repeatedly pop athletes in descending score order for `rank = 1 .. n` and write the corresponding medal or rank string directly to `result[idx]`.

```python
import heapq

MEDALS = ("Gold Medal", "Silver Medal", "Bronze Medal")


def findRelativeRanks(score: list[int]) -> list[str]:
    n = len(score)
    max_heap = [(-s, idx) for idx, s in enumerate(score)]
    heapq.heapify(max_heap)

    result = [""] * n
    for rank in range(1, n + 1):
        _, idx = heapq.heappop(max_heap)
        if rank <= 3:
            result[idx] = MEDALS[rank - 1]
        else:
            result[idx] = str(rank)
    return result
```

- **Time Complexity:** $T(n) = O(n \log n)$.
- **Auxiliary Space:** $S(n) = O(n)$.

</details>

---

## Problem 04. Take Gifts From the Richest Pile & Minimum Cost of Ropes

- **Difficulty:** 🟢 Easy
- **Problem ID:** LeetCode 2558 & GeeksforGeeks Minimum Cost of Ropes
- **Practice Links:**
  - [LeetCode #2558 – Take Gifts From the Richest Pile](https://leetcode.com/problems/take-gifts-from-the-richest-pile/)
  - [GeeksforGeeks – Minimum Cost of Ropes](https://www.geeksforgeeks.org/problems/minimum-cost-of-ropes-1587115620/1)

### Problem Description
Two classic greedy heap simulations demonstrating **extremum extraction followed by transformed re-insertion**:
- **Variant A (LeetCode #2558 – Take Gifts From the Richest Pile):** Given an integer array `gifts` denoting the number of gifts in various piles and an integer `k`, every second (for `k` seconds) choose the pile with the **maximum** number of gifts $g$ and leave behind $\lfloor \sqrt{g} \rfloor$ gifts (taking the rest). Return the total number of gifts remaining across all piles after `k` seconds.
- **Variant B (GfG – Minimum Cost of Ropes):** Given an array `ropes` of $n$ rope lengths, connecting two ropes of lengths $a$ and $b$ into a single rope of length $a + b$ incurs cost $a + b$. Return the minimum total cost required to connect all $n$ ropes into one single rope.

**Example:**
```text
Variant A: gifts = [25, 64, 9, 4, 100], k = 4  -> Output: 29  (remaining piles: [5, 8, 9, 4, 3])
Variant B: ropes = [4, 3, 2, 6]                -> Output: 29  (merge 2+3=5; 4+5=9; 6+9=15 -> 5+9+15 = 29)
```

<details>
<summary><strong>Solution & Python Implementation (Both Variants)</strong></summary>

### Algorithm Analysis
- **Variant A:** Build a Max-Heap via negation and $O(n)$ `heapify`. In each step, if `max_heap[0] == -1` (meaning every pile has $\le 1$ gift, since $\lfloor \sqrt{1} \rfloor = 1$), break early! Otherwise, compute the exact integer square root via `math.isqrt(-max_heap[0])` (avoiding floating-point precision loss) and mutate the root in one step via `heapq.heapreplace`.
- **Variant B (Huffman Coding Greedy Principle):** Ropes merged early contribute their lengths repeatedly to subsequent merge costs; therefore, the optimal greedy choice always merges the **two shortest available ropes** using a **Min-Heap**.

```python
import heapq
import math


def pickGifts(gifts: list[int], k: int) -> int:
    """Variant A (LeetCode #2558): Runs in O(n + k log n) time."""
    max_heap = [-g for g in gifts]
    heapq.heapify(max_heap)

    for _ in range(k):
        if max_heap[0] == -1:  # Early termination once maximum pile is 1
            break
        richest = -max_heap[0]
        heapq.heapreplace(max_heap, -math.isqrt(richest))

    return -sum(max_heap)


def minCostOfRopes(ropes: list[int]) -> int:
    """Variant B (GfG Minimum Cost of Ropes): Runs in O(n log n) time."""
    if len(ropes) <= 1:
        return 0

    min_heap = list(ropes)
    heapq.heapify(min_heap)

    total_cost = 0
    while len(min_heap) > 1:
        first = heapq.heappop(min_heap)
        second = heapq.heappop(min_heap)
        merged = first + second
        total_cost += merged
        heapq.heappush(min_heap, merged)

    return total_cost
```

- **Time Complexity:** Variant A runs in $O(n + k \log n)$; Variant B runs in $O(n \log n)$.
- **Auxiliary Space:** $O(n)$ for the heap array.

</details>

---

## Problem 05. Check if an Array Represents a Binary Max-Heap

- **Difficulty:** 🟢 Easy
- **Platform:** GeeksforGeeks
- **Practice Link:** [GeeksforGeeks – Does array represent Heap](https://www.geeksforgeeks.org/problems/does-array-represent-heap4345/1)

### Problem Description
Given a 0-indexed integer array `arr` of length $n$, determine whether `arr` represents a valid **Binary Max-Heap**. Return `True` if every parent dominates its children, or `False` otherwise.

**Example:**
```text
Input 1: arr = [90, 15, 10, 7, 12, 2]       -> Output: True
Input 2: arr = [9, 15, 10, 7, 12, 11]       -> Output: False (arr[0]=9 < arr[1]=15)
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
- Any contiguous array `arr[0 .. n - 1]` automatically satisfies the **Complete Binary Tree** structural property.
- To verify the **Max-Heap Order Property**, we need **only iterate over internal nodes** `i` from `0` to `(n // 2) - 1` (skipping all $\lceil n / 2 \rceil$ leaves because leaves have no children!):
  - Every internal node `i < n // 2` is guaranteed to have a valid left child `left = 2 * i + 1 < n`: if `arr[left] > arr[i]`, return `False`.
  - If `right = 2 * i + 2 < n` and `arr[right] > arr[i]`, return `False`.

```python
def isMaxHeap(arr: list[int]) -> bool:
    n = len(arr)
    for i in range(n // 2):
        left = 2 * i + 1
        right = 2 * i + 2
        if arr[left] > arr[i]:
            return False
        if right < n and arr[right] > arr[i]:
            return False
    return True
```

- **Time Complexity:** $T(n) = O(n)$ (inspects strictly $\lfloor n / 2 \rfloor$ internal nodes and performs at most $n - 1$ comparisons).
- **Auxiliary Space:** $S(n) = O(1)$.

</details>

---

## Problem 06. The K Weakest Rows in a Matrix & Delete Greatest Value in Each Row

- **Difficulty:** 🟢 Easy
- **Problem ID:** LeetCode 1337 & LeetCode 2500
- **Practice Links:**
  - [LeetCode #1337 – The K Weakest Rows in a Matrix](https://leetcode.com/problems/the-k-weakest-rows-in-a-matrix/)
  - [LeetCode #2500 – Delete Greatest Value in Each Row](https://leetcode.com/problems/delete-greatest-value-in-each-row/)

### Problem Description
- **Variant A (LeetCode #1337 – The K Weakest Rows in a Matrix):** You are given an $m \times n$ binary matrix `mat` of `1`s (soldiers, always positioned to the left) and `0`s (civilians, positioned to the right). Row $i$ is **weaker** than row $j$ if row $i$ has fewer soldiers than row $j$, or if they have the same number of soldiers and $i < j$. Return the indices of the **$k$ weakest rows** ordered from weakest to strongest.
- **Variant B (LeetCode #2500 – Delete Greatest Value in Each Row):** Given an $m \times n$ matrix `grid` of positive integers, repeatedly delete the greatest value from each row until `grid` becomes empty; in each round, add the maximum among the $m$ deleted values to the answer. Return the final accumulated answer.

**Example (Variant A):**
```text
mat = [[1,1,0,0,0],
       [1,1,1,1,0],
       [1,0,0,0,0],
       [1,1,0,0,0],
       [1,1,1,1,1]], k = 3
Output: [2, 0, 3]   (soldier counts: row 2 -> 1, row 0 -> 2, row 3 -> 2, row 1 -> 4, row 4 -> 5)
```

<details>
<summary><strong>Solution & Python Implementation (Both Variants)</strong></summary>

### Algorithm Analysis
- **Variant A ($O(m(\log n + \log k))$):**
  1. Because every row is monotonic (`[1, ..., 1, 0, ..., 0]`), count soldiers via **Binary Search** in $O(\log n)$ time rather than $O(n)$ `sum(row)`.
  2. Finding the **$k$ smallest `(soldiers, row_idx)` tuples** uses a **Bounded Max-Heap of capacity $k$** storing negated tuples `(-soldiers, -row_idx)`. Popping all $k$ items and reversing produces the exact weakest-to-strongest ordering in $O(k)$ heap space.
- **Variant B ($O(m \cdot n \log n)$):** Negate and `heapify` each row into a Max-Heap in $O(m \cdot n)$ total setup time, then execute $n$ rounds popping the maximum from all $m$ row heaps.

```python
import heapq


def _count_soldiers(row: list[int]) -> int:
    """Count leading 1s in a monotonic binary row via Binary Search in O(log n)."""
    lo, hi = 0, len(row)
    while lo < hi:
        mid = (lo + hi) // 2
        if row[mid] == 1:
            lo = mid + 1
        else:
            hi = mid
    return lo


def kWeakestRows(mat: list[list[int]], k: int) -> list[int]:
    """Variant A (LeetCode #1337): O(m * (log n + log k)) time, O(k) heap space."""
    max_heap: list[tuple[int, int]] = []  # (-soldiers, -row_idx)
    for row_idx, row in enumerate(mat):
        entry = (-_count_soldiers(row), -row_idx)
        if len(max_heap) < k:
            heapq.heappush(max_heap, entry)
        elif entry > max_heap[0]:
            heapq.heapreplace(max_heap, entry)

    result: list[int] = []
    while max_heap:
        _, neg_idx = heapq.heappop(max_heap)
        result.append(-neg_idx)
    result.reverse()
    return result


def deleteGreatestValue(grid: list[list[int]]) -> int:
    """Variant B (LeetCode #2500): Per-row Max-Heaps in O(m * n log n) time."""
    row_heaps = [[-val for val in row] for row in grid]
    for h in row_heaps:
        heapq.heapify(h)

    ans = 0
    cols = len(grid[0])
    for _ in range(cols):
        round_max = 0
        for h in row_heaps:
            val = -heapq.heappop(h)
            if val > round_max:
                round_max = val
        ans += round_max
    return ans
```

- **Time Complexity:** Variant A runs in $O(m (\log n + \log k))$ (substantially faster than $O(m \cdot n + m \log m)$ on wide/tall matrices); Variant B runs in $O(m \cdot n \log n)$.
- **Auxiliary Space:** Variant A uses strictly $O(k)$ heap space; Variant B uses $O(m \cdot n)$.

</details>

---

---

# Part 5: Coding Practice – Medium & Hard Level

## Problem 07. Kth Largest Element in an Array

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 215 | GfG: K largest elements
- **Practice Links:** [LeetCode #215](https://leetcode.com/problems/kth-largest-element-in-an-array/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/k-largest-elements4206/1)

### Problem Description
Given an unsorted integer array `nums` and an integer $k$ ($1 \le k \le \text{len}(\text{nums})$), return the **$k$-th largest element** in the array (note that it is the $k$-th largest element in sorted order, not the $k$-th distinct element). Solve it **without sorting the full array**.

**Example:**
```text
Input 1: nums = [3, 2, 1, 5, 6, 4], k = 2             -> Output: 5
Input 2: nums = [3, 2, 3, 1, 2, 4, 5, 5, 6], k = 4    -> Output: 4
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
Seed a **Bounded Min-Heap of fixed size $k$** with the first $k$ elements `nums[:k]` via $O(k)$ `heapq.heapify`. Scan the remaining $n - k$ elements:
- Compare each candidate `x` against the gatekeeper root `min_heap[0]` in $O(1)$ time.
- Whenever `x > min_heap[0]`, evict `min_heap[0]` and insert `x` in one step via `heapq.heapreplace(min_heap, x)` in $O(\log k)$ time.
- Upon completion, `min_heap` holds the exact $k$ largest numbers of `nums`, so its minimum `min_heap[0]` is the $k$-th largest element!

*(Engineering Note: Unlike naive 2-way Quickselect—which can degrade to $\Theta(n^2)$ on adversarial duplicate-heavy inputs—a bounded Min-Heap guarantees deterministic $O(n \log k)$ worst-case time, uses $O(k)$ extra space, and leaves the input `nums` unmodified).*

```python
import heapq


def findKthLargest(nums: list[int], k: int) -> int:
    min_heap = nums[:k]
    heapq.heapify(min_heap)

    for x in nums[k:]:
        if x > min_heap[0]:
            heapq.heapreplace(min_heap, x)

    return min_heap[0]
```

- **Time Complexity:** $T(n, k) = O(k + (n - k) \log k) = O(n \log k)$.
- **Auxiliary Space:** $S(k) = O(k)$.

</details>

---

## Problem 08. Top K Frequent Elements

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 347 | GfG: Top K Frequent Elements in Array
- **Practice Links:** [LeetCode #347](https://leetcode.com/problems/top-k-frequent-elements/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/top-k-frequent-elements-in-array/1)

### Problem Description
Given an integer array `nums` and an integer `k`, return the `k` most frequent elements (you may return the answer in any order; the answer is guaranteed to be unique). Your algorithm's time complexity must be **strictly better than $O(n \log n)$**.

**Example:**
```text
Input:  nums = [1, 1, 1, 2, 2, 3], k = 2
Output: [1, 2]
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
Combine a Hash Table with a Bounded Min-Heap in a two-stage pipeline:
1. **Stage 1 – Linear Frequency Aggregation (`collections.Counter`):** Count occurrences of every distinct number in $O(n)$ time across $u \le n$ unique keys.
2. **Stage 2 – Bounded Min-Heap Filtering ($O(u \log k)$):**
   - If `k >= u`, return `list(freq_map.keys())` immediately in $O(n)$ total time!
   - Otherwise, maintain a Min-Heap of capacity $k$ storing `(freq, num)` tuples. Whenever `freq > min_heap[0][0]`, call `heapreplace`. Stage 2 runs in $O(u \log k)$, beating $O(n \log n)$ full sorting whenever $k < n$.

```python
from collections import Counter
import heapq


def topKFrequent(nums: list[int], k: int) -> list[int]:
    freq_map = Counter(nums)
    if k >= len(freq_map):
        return list(freq_map.keys())

    min_heap: list[tuple[int, int]] = []
    for num, freq in freq_map.items():
        if len(min_heap) < k:
            heapq.heappush(min_heap, (freq, num))
        elif freq > min_heap[0][0]:
            heapq.heapreplace(min_heap, (freq, num))

    return [num for _, num in min_heap]
```

- **Time Complexity:** $T(n, k) = O(n + u \log k) \le O(n \log k)$ where $u$ is the number of unique values.
- **Auxiliary Space:** $S(u, k) = O(u + k) = O(u)$.

</details>

---

## Problem 09. K Closest Points to Origin

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 973 | GfG: K Closest Points to Origin
- **Practice Links:** [LeetCode #973](https://leetcode.com/problems/k-closest-points-to-origin/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/k-closest-points-to-origin--172242/1)

### Problem Description
Given an array of `points` where `points[i] = [x_i, y_i]` represents a point on the X-Y plane and an integer $k$, return the **$k$ closest points to the origin $(0, 0)$** under Euclidean distance (you may return the answer in any order).

**Example:**
```text
Input:  points = [[3, 3], [5, -1], [-2, 4]], k = 2
Output: [[3, 3], [-2, 4]]   (squared distances are 18, 26, 20 -> select 18 and 20)
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
1. **Eliminate Floating-Point Square Roots:** Because $\sqrt{z}$ is strictly monotonically increasing for $z \ge 0$, $\sqrt{x_1^2 + y_1^2} < \sqrt{x_2^2 + y_2^2} \iff x_1^2 + y_1^2 < x_2^2 + y_2^2$. Comparing exact integer squared distances `dist_sq = x*x + y*y` avoids costly `math.sqrt` calls and floating-point rounding hazards.
2. **Tracking Top-$k$ SMALLEST Distances $\implies$ Bounded Max-Heap of capacity $k$!**
   - Store negated squared distances `(-dist_sq, x, y)` in a heap of capacity $k$.
   - The root `max_heap[0]` tracks the **farthest point among the current $k$ closest candidates**.
   - Whenever a new point is closer (`-dist_sq > max_heap[0][0]`), evict the farthest candidate via `heapq.heapreplace` in $O(\log k)$ time.

```python
import heapq


def kClosest(points: list[list[int]], k: int) -> list[list[int]]:
    if k >= len(points):
        return points

    max_heap: list[tuple[int, int, int]] = []
    for x, y in points:
        neg_dist_sq = -(x * x + y * y)
        if len(max_heap) < k:
            heapq.heappush(max_heap, (neg_dist_sq, x, y))
        elif neg_dist_sq > max_heap[0][0]:
            heapq.heapreplace(max_heap, (neg_dist_sq, x, y))

    return [[x, y] for _, x, y in max_heap]
```

- **Time Complexity:** $T(n, k) = O(n \log k)$.
- **Auxiliary Space:** $S(k) = O(k)$.

</details>

---

## Problem 10. Task Scheduler (Max-Heap + Cooldown Queue)

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 621 | GfG: Task Scheduler
- **Practice Links:** [LeetCode #621](https://leetcode.com/problems/task-scheduler/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/task-scheduler/1)

### Problem Description
You are given an array of CPU `tasks`, each represented by an uppercase letter `'A'` through `'Z'`, and a non-negative cooling integer `n`. Identical tasks must be separated by **at least `n` CPU intervals**. In each interval, the CPU may either execute one task or sit `idle`. Return the **minimum total number of CPU intervals** required to complete all tasks.

**Example:**
```text
Input:  tasks = ["A", "A", "A", "B", "B", "B"], n = 2
Output: 8
Explanation: Optimal schedule: A -> B -> idle -> A -> B -> idle -> A -> B (8 intervals).
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
Pair a **Max-Heap of available task frequencies** with a **FIFO Cooldown Queue (`collections.deque`)**:
1. **Greedy Priority Rule:** Among all currently unlocked task types, always schedule the task with the **highest remaining count** first. Deferring high-frequency tasks would leave duplicates stranded at the end with forced idle gaps between them.
2. **Monotonic Cooldown `deque`:** Executing a task at cycle `time` with `remaining > 0` locks that task type for `n` subsequent intervals, meaning it becomes eligible again at cycle `ready_time = time + n + 1`. Appending `(-remaining, time + n + 1)` to `cooldown_q` naturally maintains `ready_time` in monotonically sorted order—so unlocking ready tasks at the start of each cycle checks `cooldown_q[0]` in $O(1)$!
3. **$O(1)$ Idle Fast-Forward:** Whenever `max_heap` is empty while `cooldown_q` is non-empty, instead of ticking `time += 1` across potentially huge `n`, jump the clock directly via `time = cooldown_q[0][1]` (or `cooldown_q[0][1] - 1` before incrementing)!

```python
from collections import Counter, deque
import heapq


def leastInterval(tasks: list[str], n: int) -> int:
    max_heap = [-cnt for cnt in Counter(tasks).values()]
    heapq.heapify(max_heap)

    # FIFO queue storing (neg_remaining_count, ready_cycle_1_based)
    cooldown_q: deque[tuple[int, int]] = deque()
    time = 0

    while max_heap or cooldown_q:
        if not max_heap:
            # Fast-forward clock across idle cycles directly to next ready cycle
            time = cooldown_q[0][1]
        else:
            time += 1

        # Unlock any task whose cooldown has expired by current cycle `time`
        while cooldown_q and cooldown_q[0][1] <= time:
            neg_rem, _ = cooldown_q.popleft()
            heapq.heappush(max_heap, neg_rem)

        # Execute the available task with the largest remaining frequency
        neg_cnt = heapq.heappop(max_heap)
        remaining = (-neg_cnt) - 1
        if remaining > 0:
            cooldown_q.append((-remaining, time + n + 1))

    return time
```

- **Time Complexity:** $T(|T|) = O(|T| \log \Sigma) = O(|T|)$ because at most $\Sigma \le 26$ distinct task types ever reside in the heap ($\log_2 26 < 5$, a small constant!) and idle stretches are fast-forwarded in $O(1)$.
- **Auxiliary Space:** $S(\Sigma) = O(1)$ (at most 26 entries across `max_heap` and `cooldown_q`).

</details>

---

## Problem 11. Merge K Sorted Lists & Arrays

- **Difficulty:** 🔴 Hard
- **Problem ID:** LeetCode 23 | GfG: Merge K Sorted Arrays
- **Practice Links:**
  - [LeetCode #23 – Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/)
  - [GeeksforGeeks – Merge k Sorted Arrays](https://www.geeksforgeeks.org/problems/merge-k-sorted-arrays/1)

### Problem Description
You are given an array of $K$ singly linked lists (or $K$ sorted arrays), each sorted in ascending order. Merge all $K$ sorted sequences into **one single sorted sequence** containing all $N$ total elements and return it.

**Example:**
```text
Input:  lists = [1 -> 4 -> 5,  1 -> 3 -> 4,  2 -> 6]
Output: 1 -> 1 -> 2 -> 3 -> 4 -> 4 -> 5 -> 6
```

<details>
<summary><strong>Solution & Python Implementation (Linked Lists & Arrays)</strong></summary>

### Algorithm Analysis
- Concatenating and sorting all items takes $O(N \log N)$ time and $O(N)$ extra space; merging lists two-by-two sequentially degrades to $O(N \cdot K)$. Instead, **$K$-Way Min-Heap Merge** achieves optimal $O(N \log K)$ time and $O(K)$ extra space!
- At any step, the next global minimum must be one of the $K$ frontier heads of the $K$ sequences. We maintain a **Min-Heap of size at most $K$**:
  - **Safe Tie-Breaking for `ListNode`:** Because `ListNode` does not implement `__lt__`, pushing `(node.val, node)` crashes with `TypeError` whenever two frontier nodes share the same integer `val`! Including the unique stream index `list_idx` as the second tuple field `(node.val, list_idx, node)` guarantees tie resolution without ever comparing `ListNode` instances.
  - Popping the minimum node splices it directly onto `tail.next` in $O(1)$ space, and if `node.next` exists, pushes `(node.next.val, list_idx, node.next)` into the heap in $O(\log K)$ time.

```python
import heapq
from typing import Optional


class ListNode:
    def __init__(self, val: int = 0, next: Optional["ListNode"] = None) -> None:
        self.val = val
        self.next = next


def mergeKLists(lists: list[Optional[ListNode]]) -> Optional[ListNode]:
    """LeetCode #23: Merge K sorted linked lists in O(N log K) time and O(K) space."""
    min_heap: list[tuple[int, int, ListNode]] = []
    for list_idx, head in enumerate(lists):
        if head is not None:
            min_heap.append((head.val, list_idx, head))
    heapq.heapify(min_heap)  # O(K) bulk initialization

    dummy = ListNode(0)
    tail = dummy

    while min_heap:
        _, list_idx, node = heapq.heappop(min_heap)
        tail.next = node
        tail = node
        if node.next is not None:
            heapq.heappush(min_heap, (node.next.val, list_idx, node.next))

    return dummy.next


def mergeKSortedArrays(arrays: list[list[int]]) -> list[int]:
    """GfG Merge K Sorted Arrays: O(N log K) time and O(K) auxiliary heap space."""
    min_heap: list[tuple[int, int, int]] = []
    for arr_idx, arr in enumerate(arrays):
        if arr:
            min_heap.append((arr[0], arr_idx, 0))
    heapq.heapify(min_heap)

    merged: list[int] = []
    while min_heap:
        val, arr_idx, elem_idx = heapq.heappop(min_heap)
        merged.append(val)
        next_elem_idx = elem_idx + 1
        if next_elem_idx < len(arrays[arr_idx]):
            next_val = arrays[arr_idx][next_elem_idx]
            heapq.heappush(min_heap, (next_val, arr_idx, next_elem_idx))

    return merged
```

- **Time Complexity:** $T(N, K) = O(K + N \log K) = O(N \log K)$ where $N$ is the total element count across all $K$ lists.
- **Auxiliary Space:** $S(K) = O(K)$ for the frontier Min-Heap (reusing existing `ListNode` objects in-place).

</details>

---

## Problem 12. Find Median from Data Stream (Two-Heap Pattern)

- **Difficulty:** 🔴 Hard
- **Problem ID:** LeetCode 295 | GfG: Find median in a stream
- **Practice Links:**
  - [LeetCode #295 – Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/)
  - [GeeksforGeeks – Find median in a stream](https://www.geeksforgeeks.org/problems/find-median-in-a-stream-1587115620/1)

### Problem Description
The **median** is the middle value in an ordered integer list (if the size of the list is even, the median is the arithmetic mean of the two middle values). Implement the `MedianFinder` class to support streaming insertions and instant median queries:
- `MedianFinder()`: Initialize the empty data structure.
- `addNum(num: int) -> None`: Ingest integer `num` from the data stream.
- `findMedian() -> float`: Return the exact median of all elements ingested so far.

**Example:**
```text
addNum(1), addNum(2) -> findMedian() returns 1.5
addNum(3)            -> findMedian() returns 2.0
```

<details>
<summary><strong>Solution & Python Implementation (Two-Heap Partitioning)</strong></summary>

### Algorithm Analysis
Maintaining a sorted dynamic array via `bisect.insort` incurs $O(n)$ shifting cost per insertion. Instead, **Symmetric Two-Heap Partitioning** splits all ingested numbers dynamically across two balanced heaps:
1. **`_lower_max` (Max-Heap via negated keys):** Stores the **smaller half** ($\lceil n / 2 \rceil$ elements); its root `-_lower_max[0]` exposes the maximum of the lower half in $O(1)$.
2. **`_upper_min` (Standard Min-Heap):** Stores the **larger half** ($\lfloor n / 2 \rfloor$ elements); its root `_upper_min[0]` exposes the minimum of the upper half in $O(1)$.

```text
   Smaller Half (Max-Heap: _lower_max)        Larger Half (Min-Heap: _upper_min)
   [ ... small values <=  max_lower ]  <===>  [ min_upper  <= large values ... ]
                              ^                     ^
                              |____ Median Boundary _|
```

Every `addNum(num)` preserves two invariants:
- **Order Invariant:** $\max(\text{lower}) \le \min(\text{upper})$.
- **Size Balance Invariant:** $|\text{\_lower\_max}| == |\text{\_upper\_min}|$ (even $n$) or $|\text{\_lower\_max}| == |\text{\_upper\_min}| + 1$ (odd $n$).

**Streamlined 2-Step Rebalancing via `heappushpop`:**
- When `len(_lower_max) == len(_upper_min)` (we want `_lower_max` to gain 1 item): filter `num` through `_upper_min` via `smallest_upper = heapq.heappushpop(_upper_min, num)` and push `-smallest_upper` onto `_lower_max` (strictly **2 heap calls**!).
- When `len(_lower_max) == len(_upper_min) + 1` (we want `_upper_min` to gain 1 item): filter `-num` through `_lower_max` via `largest_lower = -heapq.heappushpop(_lower_max, -num)` and push `largest_lower` onto `_upper_min` (strictly **2 heap calls**!).

```python
import heapq


class MedianFinder:
    """Continuous streaming median tracker: O(log n) update and O(1) query time."""

    def __init__(self) -> None:
        self._lower_max: list[int] = []  # Max-Heap for smaller half (negated ints)
        self._upper_min: list[int] = []  # Min-Heap for larger half

    def addNum(self, num: int) -> None:
        if len(self._lower_max) == len(self._upper_min):
            smallest_upper = heapq.heappushpop(self._upper_min, num)
            heapq.heappush(self._lower_max, -smallest_upper)
        else:
            largest_lower = -heapq.heappushpop(self._lower_max, -num)
            heapq.heappush(self._upper_min, largest_lower)

    def findMedian(self) -> float:
        if not self._lower_max:
            raise ValueError("Cannot compute median of an empty stream")
        if len(self._lower_max) > len(self._upper_min):
            return float(-self._lower_max[0])
        return (-self._lower_max[0] + self._upper_min[0]) / 2.0
```

- **Time Complexity:**
  - `addNum`: $O(\log n)$ worst-case (requiring only 1 `heappushpop` + 1 `heappush` per element).
  - `findMedian`: **$O(1)$**.
- **Space Complexity:** $S(n) = O(n)$ total space across the two heaps.

</details>

---

> © 2026 Dr. Minh Duc Vu – Faculty of Data Science and Artificial Intelligence, National Economics University (NEU).
