# 📝 Practice Problems, Conceptual Quizzes & Coding Exercises: Hash Functions, Hash Tables & Collision Resolution

**Last updated:** December 19, 2026

> **Course:** Data Structures and Algorithms in Python (DSAI1002)  
> **Lecturer:** Dr. Minh Duc Vu (`minhvd@neu.edu.vn`) – Faculty of Data Science and Artificial Intelligence, National Economics University (NEU)  
> **Topic:** Hash Functions, Hash Tables & Collision Resolution  
> **References:** Cormen et al. (*Introduction to Algorithms – CLRS*, Chapter 11); Goodrich, Tamassia & Goldwasser (*Data Structures and Algorithms in Python*, Chapter 10); Narasimha Karumanchi (*Data Structures and Algorithmic Thinking with Python*, Chapter 11).  
> **Structure of this Document:**
> - **Part 1:** Conceptual Multiple-Choice Quizzes (12 questions `Quiz 01`–`Quiz 12` with detailed answers and explanations)
> - **Part 2:** Theoretical & Analytical Problems (5 in-depth trace, complexity, and architectural problems `T1`–`T5`)
> - **Part 3:** Core ADT Implementation & Operations – Separate Chaining, Open Addressing & Rolling Hash (3 comprehensive from-scratch problems `C01`–`C03`)
> - **Part 4:** Coding Practice – Easy Level (6 curated LeetCode & GeeksforGeeks problems `01`–`06` with complete Python solutions)
> - **Part 5:** Coding Practice – Medium Level (6 curated LeetCode & GeeksforGeeks problems `07`–`12` with complete Python solutions)

---

## 📌 Coding Problem Set Index (LeetCode & GeeksforGeeks)

### Group I: Core Data Structures & ADT Operations

| No. | Problem Name | Structure / Mechanism | Core Operations | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| C01 | **Design HashSet & HashMap (Separate Chaining)** | Separate Chaining | `add`/`put`, `get`, `remove`, `contains`, dynamic resizing when $\alpha > 0.75$ | [#705](https://leetcode.com/problems/design-hashset/) \| [#706](https://leetcode.com/problems/design-hashmap/) | [GfG Hashing Chaining](https://www.geeksforgeeks.org/problems/separate-chaining-in-hashing-1587115621/1) |
| C02 | **Design Open-Addressing HashMap** | Linear Probing + `_TOMBSTONE` | `put` (tombstone recycling), `get`, `remove` (`_TOMBSTONE`), tombstone compaction | [#706](https://leetcode.com/problems/design-hashmap/) | [GfG Linear Probing](https://www.geeksforgeeks.org/problems/linear-probing-in-hashing-1587115620/1) |
| C03 | **Polynomial Rolling Hash & Rabin-Karp Search** | Horner's Rule Rolling Hash | $O(1)$ sliding-window hash update, Las Vegas exact match in expected $O(n + m)$ | [#28](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/) | [GfG Rabin-Karp](https://www.geeksforgeeks.org/problems/search-pattern-rabin-karp-algorithm--141631/1) |

### Group II: Hands-on Coding Practice – Easy Level

| No. | Problem Name | Difficulty | Core Technique | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| 01 | **Two Sum** | 🟢 Easy | One-Pass Complement Lookup (`target - x`) with Hash Map | [#1](https://leetcode.com/problems/two-sum/) | [GfG Practice](https://www.geeksforgeeks.org/problems/key-pair5616/1) |
| 02 | **Contains Duplicate I & II** | 🟢 Easy | Global Hash Set & Bounded Sliding-Window Hash Set of size $k$ | [#217](https://leetcode.com/problems/contains-duplicate/) \| [#219](https://leetcode.com/problems/contains-duplicate-ii/) | [GfG Practice](https://www.geeksforgeeks.org/problems/k-distance-from-root/1) |
| 03 | **Valid Anagram** | 🟢 Easy | Character Frequency Counter Hash Map | [#242](https://leetcode.com/problems/valid-anagram/) | [GfG Practice](https://www.geeksforgeeks.org/problems/anagram-1587115620/1) |
| 04 | **Isomorphic Strings** | 🟢 Easy | Bidirectional Bijection Hash Mapping (`s_to_t` & `t_to_s`) | [#205](https://leetcode.com/problems/isomorphic-strings/) | [GfG Practice](https://www.geeksforgeeks.org/problems/isomorphic-strings-1587115620/1) |
| 05 | **First Unique Character in a String** | 🟢 Easy | Two-Pass Frequency Hash Map | [#387](https://leetcode.com/problems/first-unique-character-in-a-string/) | [GfG Practice](https://www.geeksforgeeks.org/problems/non-repeating-character-1587115620/1) |
| 06 | **Intersection of Two Arrays** | 🟢 Easy | $O(1)$ Set Membership & In-place Deduplication | [#349](https://leetcode.com/problems/intersection-of-two-arrays/) | [GfG Practice](https://www.geeksforgeeks.org/problems/intersection-of-two-arrays2404/1) |

### Group III: Hands-on Coding Practice – Medium Level

| No. | Problem Name | Difficulty | Core Technique | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| 07 | **Group Anagrams** | 🟡 Medium | Canonical 26-Tuple Character Frequency Key in $O(N \cdot K)$ | [#49](https://leetcode.com/problems/group-anagrams/) | [GfG Practice](https://www.geeksforgeeks.org/problems/print-anagrams-together/1) |
| 08 | **Subarray Sum Equals K** | 🟡 Medium | Prefix Sum + Frequency Hash Map seeded with `{0: 1}` | [#560](https://leetcode.com/problems/subarray-sum-equals-k/) | [GfG Practice](https://www.geeksforgeeks.org/problems/subarrays-with-sum-k/1) |
| 09 | **Longest Consecutive Sequence** | 🟡 Medium | Hash Set + Sequence-Start Guard (`x - 1 not in S`) in $O(n)$ | [#128](https://leetcode.com/problems/longest-consecutive-sequence/) | [GfG Practice](https://www.geeksforgeeks.org/problems/longest-consecutive-subsequence2449/1) |
| 10 | **Longest Substring Without Repeating Characters** | 🟡 Medium | Sliding Window + Last-Seen Character Index Hash Map | [#3](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | [GfG Practice](https://www.geeksforgeeks.org/problems/length-of-the-longest-substring3036/1) |
| 11 | **Contiguous Array** | 🟡 Medium | `0 -> -1, 1 -> +1` Transform + Earliest Prefix Balance Index Map | [#525](https://leetcode.com/problems/contiguous-array/) | [GfG Practice](https://www.geeksforgeeks.org/problems/largest-subarray-of-0s-and-1s/1) |
| 12 | **LRU Cache** | 🟡 Medium | Hybrid Hash Map + Sentinel Doubly Linked List for strict $O(1)$ `get`/`put` | [#146](https://leetcode.com/problems/lru-cache/) | [GfG Practice](https://www.geeksforgeeks.org/problems/lru-cache/1) |

---

# Part 1: Conceptual Multiple-Choice Quizzes

### Quiz 01. Two-Stage Hash Pipeline: Hash Code Map vs. Compression Map
In the canonical architecture of a hash table backed by a physical bucket array of capacity $m$, what is the exact engineering purpose of decomposing a hash function into two distinct stages $h(k) = h_2(h_1(k))$?

- [ ] A. Stage $h_1$ sorts keys lexicographically, whereas stage $h_2$ performs binary search across the array of capacity $m$.
- [ ] B. The **Hash Code Map** $h_1: U \to \mathbb{Z}$ translates an arbitrary domain key (string, tuple, composite object) into an unbounded integer independent of table capacity, whereas the **Compression Map** $h_2: \mathbb{Z} \to \{0, 1, \dots, m-1\}$ folds that integer into a valid physical bucket index.
- [ ] C. Stage $h_1$ is invoked exclusively during insertions, whereas stage $h_2$ is invoked exclusively during deletions.
- [ ] D. Combining $h_1$ and $h_2$ mathematically guarantees zero collisions across all possible input key sets.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- **Stage 1 – Hash Code Map ($h_1: U \to \mathbb{Z}$):** Owned by the key type itself (implemented via `__hash__()` in Python). It converts arbitrary hashable objects into machine integers without needing to know how large the enclosing hash table currently is.
- **Stage 2 – Compression Map ($h_2: \mathbb{Z} \to \{0, \dots, m-1\}$):** Owned by the hash table implementation (e.g., prime Division $z \bmod m$ or universal MAD compression). When the hash table dynamically resizes to a new capacity $m'$, cached $h_1(k)$ values can be reused immediately and re-compressed using $m'$.
- Note: Because $|U| \gg m$, by the Pigeonhole Principle no deterministic hash function can eliminate collisions for arbitrary inputs.

</details>

---

### Quiz 02. Prime Table Capacity $m$ in the Division Compression Method
When applying the Division compression map $h_2(z) = z \bmod m$, why is choosing a **prime number** $m$ (not close to a power of $2$ or $10$) strongly preferred over choosing a composite number such as $m = 1000$ or $m = 2^p$?

- [ ] A. Modern CPUs execute integer division modulo prime numbers faster than bitwise masking with $2^p$.
- [ ] B. If real-world hash codes exhibit an arithmetic stride $d > 1$ sharing a common divisor with $m$ ($\gcd(d, m) = c > 1$), then all keys of the form $z = q \cdot d$ map exclusively to multiples of $c$, leaving $(1 - 1/c)$ of the buckets permanently unused; a prime $m$ ensures $\gcd(d, m) = 1$ for virtually all natural data strides.
- [ ] C. Python's memory allocator forbids creating `list` buffers whose lengths are composite integers.
- [ ] D. Choosing a prime $m$ allows the load factor $\alpha$ in Open Addressing to exceed $2.0$.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- Suppose invoice keys are multiples of $25$ (`2500, 2525, 2550, ...`) and $m = 1000$. Since $\gcd(25, 1000) = 25$, every compressed index $z \bmod 1000$ is divisible by $25$, confining all records to just $1000 / 25 = 40$ buckets ($96\%$ of the table remains permanently empty!).
- Similarly, if $m = 2^p$ is paired with a weak hash code map, $z \bmod 2^p$ extracts only the $p$ least significant bits and discards all higher-order bits completely.
- Selecting a prime $m$ (e.g., $m = 1009$) guarantees $\gcd(d, 1009) = 1$ for every stride $d$ not divisible by $1009$, dispersing periodic key patterns across all $m$ buckets and ensuring all bits of $z$ influence the bucket index.

</details>

---

### Quiz 03. Polynomial Rolling Hash vs. Additive Character-Code Sum
Compare two string hash code maps for a string $s = s_0 s_1 \dots s_{L-1}$:
1. Additive character sum: $h_{\text{sum}}(s) = \sum_{i=0}^{L-1} \text{ord}(s_i)$.
2. Polynomial rolling hash evaluated via Horner's Rule with base $a = 31$: $h_{\text{poly}}(s) = \sum_{i=0}^{L-1} \text{ord}(s_i) \cdot a^{L-1-i}$.

Which statement best explains why Polynomial Rolling Hash vastly outperforms the additive character sum?

- [ ] A. $h_{\text{sum}}$ requires $O(L^2)$ operations, whereas $h_{\text{poly}}$ runs in $O(1)$ time.
- [ ] B. Because integer addition is commutative, $h_{\text{sum}}$ assigns identical hash codes to all anagrams (e.g., `"stop"`, `"tops"`, `"pots"`, `"spot"`) and produces a tiny range of small integers; in contrast, $h_{\text{poly}}$ weights each character position by $a^{L-1-i}$, distinguishing character order while still running in $O(L)$ time via Horner's Rule.
- [ ] C. $h_{\text{poly}}$ is mathematically guaranteed never to collide on any two distinct strings.
- [ ] D. $h_{\text{sum}}$ cannot process uppercase ASCII letters.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- Under $h_{\text{sum}}$, commutativity forces $100\%$ collision across every character permutation of a word, and a 10-character ASCII string maps only into $[0, 1270]$, leaving large tables mostly empty.
- Polynomial rolling hash incorporates positional powers $a^{L-1-i}$ (commonly $a \in \{31, 33, 37, 257\}$), breaking permutation symmetry so $h_{\text{poly}}(\text{"NEU"}) \neq h_{\text{poly}}(\text{"UEN"})$. Using Horner's Rule ($h \leftarrow h \cdot a + \text{ord}(s_i)$), the entire polynomial is evaluated in just $L$ multiplications and $L$ additions ($O(L)$).

</details>

---

### Quiz 04. Python's `__hash__` & `__eq__` Contract and Mutability Hazard
Which statement **accurately** describes Python's hashability contract and explains why built-in mutable containers (`list`, `dict`, `set`) cannot be used as dictionary keys?

- [ ] A. The contract requires that whenever `hash(a) == hash(b)`, it must always hold that `a == b`.
- [ ] B. The contract requires that `a == b` implies `hash(a) == hash(b)` and that an object's hash value never changes over its lifetime; if a mutable key's state changed after insertion into a `dict`, its hash code would shift to a different bucket, causing subsequent lookups to silently fail to locate the stored object.
- [ ] C. Lists are disallowed as keys solely because `list` instances allocate more heap bytes than `tuple` instances.
- [ ] D. Every `tuple` instance is unconditionally hashable, even if one of its elements is a `list` (such as `([1, 2], "NEU")`).

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- **Implication Direction:** $a == b \implies \text{hash}(a) == \text{hash}(b)$. The converse does **not** hold: distinct objects ($a \neq b$) may share the same hash value (an ordinary hash collision).
- **Hash Invariance:** A hash table places key $k$ into bucket $h(k) \bmod m$ at insertion time. Mutating attributes participating in `__hash__` alters `hash(k)`, directing future `dict[k]` lookups to the wrong bucket and corrupting table invariants. Consequently, Python sets `__hash__ = None` on `list`, `dict`, and `set`.
- A `tuple` is hashable **if and only if every element recursively contained inside it is also hashable** (`hash(([1, 2], "NEU"))` raises `TypeError: unhashable type: 'list'`).

</details>

---

### Quiz 05. Load Factor $\alpha = n / m$ in Separate Chaining vs. Open Addressing
Let $n$ denote the number of stored entries and $m$ denote the number of bucket slots in the table array. Which statement regarding the load factor $\alpha = n / m$ is **correct**?

- [ ] A. In both Separate Chaining and Open Addressing, $\alpha$ can never exceed $1.0$.
- [ ] B. In Separate Chaining, $\alpha$ represents the average chain length per bucket and may exceed $1$ ($\alpha > 1$, with expected lookup degrading gracefully as $O(1 + \alpha)$); in Open Addressing, each array slot holds at most one entry so $\alpha \le 1$ is a strict physical ceiling (and in practice $\alpha < 1$, typically $\le 0.66$, is required so probe chains terminate on empty slots).
- [ ] C. In Open Addressing, pushing $\alpha$ as close to $1.0$ as possible maximizes lookup speed due to optimal RAM utilization.
- [ ] D. Load factor $\alpha$ depends solely on CPU clock speed rather than on $n$ and $m$.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- **Separate Chaining:** Each bucket stores a reference to an external auxiliary chain, so a table of $m = 10$ buckets can store $n = 30$ items ($\alpha = 3.0$). Under SUHA, expected search time scales linearly with $\alpha$ as $\Theta(1 + \alpha)$.
- **Open Addressing:** All entries reside directly inside the $m$ slots of the primary array, enforcing $n \le m \iff \alpha \le 1$. Moreover, as $\alpha \to 1$, expected probe counts ($\approx \frac{1}{1 - \alpha}$ under uniform probing and $\frac{1}{2}\left(1 + \frac{1}{(1-\alpha)^2}\right)$ under Linear Probing) blow up hyperbolically, and unsuccessful searches strictly require at least one `None` slot to terminate, mandating dynamic resizing around $\alpha_{\max} \approx 0.5\text{--}0.66$.

</details>

---

### Quiz 06. The Birthday Paradox and Collision Inevitability
Suppose keys are hashed uniformly and independently into a hash table with $m = 365$ buckets. Approximately how many keys $n$ must be inserted before the probability of experiencing **at least one collision** exceeds $50\%$?

- [ ] A. $n = 183$ keys (roughly $m / 2$).
- [ ] B. $n = 366$ keys (by the Pigeonhole Principle).
- [ ] C. Only $n = 23$ keys (corresponding to a tiny load factor $\alpha \approx 6.3\%$, governed by the asymptotic scaling $n \approx 1.18\sqrt{m}$).
- [ ] D. $n = 100$ keys.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: C**

**Explanation:**
- The Pigeonhole Principle gives the $100\%$ certainty threshold at $n = m + 1 = 366$.
- By contrast, the Birthday Paradox demonstrates that the $50\%$ collision threshold occurs dramatically earlier at:
  $$n \approx \sqrt{2m \ln 2} \approx 1.177\sqrt{m}$$
  For $m = 365$, inserting just $n = 23$ keys already yields a $50.73\%$ chance of collision! In practical engineering, **collisions cannot be avoided merely by moderate over-allocation; every hash table must implement a sound collision resolution mechanism**.

</details>

---

### Quiz 07. Primary Clustering vs. Secondary Clustering
What is the fundamental distinction between **Primary Clustering** in Linear Probing and **Secondary Clustering** in Quadratic Probing?

- [ ] A. Primary clustering occurs only when $m$ is prime, whereas secondary clustering occurs only when $m$ is even.
- [ ] B. In Primary Clustering, contiguous runs of occupied slots coalesce into long blocks — any key hashing **anywhere inside** a block of length $L$ must scan to its end and extend that block by 1 slot (*winner-takes-all snowball effect*); in Secondary Clustering, only keys sharing the **exact same initial home bucket** $h_1(k_1) = h_1(k_2)$ follow the same quadratic probe trajectory.
- [ ] C. Secondary clustering degrades probe lengths much more severely than primary clustering.
- [ ] D. Both Linear Probing and Double Hashing suffer identically from primary clustering.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- **Primary Clustering (Linear Probing $h(k, i) = (h_1(k) + i) \bmod m$):** A contiguous cluster occupying $L$ slots $[a .. a + L - 1]$ captures any new key landing in $[a .. a + L]$, giving slot $a + L$ a disproportionate $\frac{L + 1}{m}$ probability of being filled next (instead of $\frac{1}{m}$) and merging adjacent clusters into super-clusters.
- **Secondary Clustering (Quadratic Probing $h(k, i) = (h_1(k) + i^2) \bmod m$):** Quadratic jumps $+1, +4, +9, \dots$ leapfrog contiguous blocks, eliminating primary clustering. However, because the offset $i^2$ depends only on probe number $i$ and not on key $k$ itself, keys with identical $h_1(k)$ trace the exact same probe sequence (a milder effect completely eliminated by Double Hashing).

</details>

---

### Quiz 08. Why Linear Probing Deletion Requires a `_TOMBSTONE` Sentinel
In an open-addressed hash table using Linear Probing, suppose three keys $k_1, k_2, k_3$ all share initial hash $h_1 = 4$ and are inserted sequentially into slots `4`, `5`, and `6`. If `remove(k_2)` naively resets slot `5` directly to `None` (`table[5] = None`), what critical failure occurs?

- [ ] A. Slot `4` containing $k_1$ is automatically reclaimed by the garbage collector.
- [ ] B. A subsequent `get(k_3)` probes slot `4` ($k_1 \neq k_3$), advances to slot `5`, encounters `None`, and prematurely terminates — returning a **false-negative lookup miss** even though $k_3$ still resides at slot `6`; furthermore, `put(k_3, v_new)` would insert a duplicate copy of $k_3$ into slot `5`!
- [ ] C. Python immediately raises `ZeroDivisionError`.
- [ ] D. Nothing goes wrong; resetting deleted slots to `None` is completely sound in Linear Probing.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- In Open Addressing, every occupied slot acts as a "bridge link" guiding searches toward later-colliding keys further along the probe sequence.
- Writing `None` into slot `5` severs that bridge:
  1. `get(k_3)` halts prematurely at slot `5`, falsely reporting $k_3$ absent.
  2. `put(k_3, v_new)` halts at slot `5` and inserts a duplicate entry rather than overwriting slot `6`, violating Map ADT key uniqueness!
- Placing a lazy-deletion sentinel `_TOMBSTONE` at slot `5` ensures **`get` steps across `_TOMBSTONE`** to reach $k_3$ at slot `6`, while **`put` remembers the earliest `_TOMBSTONE` for slot recycling** after scanning past it to confirm the key does not already exist later in the chain.

</details>

---

### Quiz 09. Coprimality Requirement in Double Hashing
Consider an open-addressed hash table of capacity $m$ employing Double Hashing:
$$h(k, i) = (h_1(k) + i \cdot h_2(k)) \bmod m \quad (i = 0, 1, \dots, m - 1)$$
What two mathematical conditions must the secondary step-size hash function $h_2(k)$ satisfy so that the probe sequence can visit **all $m$ distinct slots** of the table?

- [ ] A. $h_2(k) = 0$ and $m$ must be a multiple of $10$.
- [ ] B. $h_2(k) \neq 0$ for every key $k$, and $\gcd(h_2(k), m) = 1$ ($h_2(k)$ must be coprime to table size $m$).
- [ ] C. $h_2(k)$ must always equal $h_1(k)$ for every key $k$.
- [ ] D. $h_2(k) > m$ and $h_2(k)$ must be an even integer.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
1. **Non-zero step ($h_2(k) \neq 0$):** If $h_2(k) = 0$, every probe $i \ge 0$ stays trapped forever at the single slot $h_1(k)$!
2. **Coprimality ($\gcd(h_2(k), m) = 1$):** In the additive cyclic group $\mathbb{Z}_m$, repeatedly adding step $d = h_2(k)$ generates a subgroup cycle of cardinality $\frac{m}{\gcd(d, m)}$. If $\gcd(h_2(k), m) = c > 1$ (e.g., $m = 12, h_2(k) = 4 \implies c = 4$), the probe sequence cycles endlessly across only $12 / 4 = 3$ slots, failing to find empty space even when $9$ other slots are free!
- Two standard recipes guaranteeing $\gcd(h_2(k), m) = 1$:
  - Choose **$m$ prime** and define $h_2(k) = q - (k \bmod q) \in \{1, \dots, q\}$ for a smaller prime $q < m$.
  - Choose **$m = 2^p$** and force $h_2(k)$ to always evaluate to an **odd integer**.

</details>

---

### Quiz 10. Quadratic Probing Empty-Slot Guarantee Theorem
Under pure Quadratic Probing $h(k, i) = (h_1(k) + i^2) \bmod m$, what sufficient condition **mathematically guarantees** that inserting a new key will always locate an empty slot?

- [ ] A. Having at least one empty slot ($\alpha < 1.0$) for any arbitrary integer $m$.
- [ ] B. Table capacity $m$ is a **prime number** and the table is strictly less than half full (**load factor $\alpha < 0.5$**, i.e., $n < m / 2$).
- [ ] C. Table capacity $m$ is a multiple of $4$ and $\alpha = 0.9$.
- [ ] D. Quadratic Probing can never find an empty slot once two collisions occur.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- **Quadratic Probing Theorem:** When $m$ is an odd prime, the first $\lceil m/2 \rceil$ probes $i \in \{0, 1, \dots, \lfloor m/2 \rfloor\}$ are guaranteed to inspect $\lceil m/2 \rceil$ **mutually distinct buckets**.
- *Proof by contradiction:* Suppose $0 \le i < j \le \lfloor m/2 \rfloor$ yield the same slot: $(h_1(k) + i^2) \equiv (h_1(k) + j^2) \pmod m \iff (j - i)(j + i) \equiv 0 \pmod m$. Since $m$ is prime, $m \mid (j - i)$ or $m \mid (j + i)$, which is impossible because $0 < j - i \le j + i < m$.
- Consequently, whenever fewer than $m / 2$ slots are occupied ($\alpha < 0.5$), by the Pigeonhole Principle at least one of those $\lceil m/2 \rceil$ distinct probed slots must be empty! Conversely, if $m$ is composite or $\alpha \ge 0.5$, Quadratic Probing can cycle endlessly over occupied slots even when empty slots remain elsewhere.

</details>

---

### Quiz 11. Amortized $O(1)$ vs. Worst-Case $O(n)$ Dynamic Rehashing
When inserting an element pushes a hash table past its maximum load factor threshold ($\alpha > \alpha_{\max}$), the table allocates a new array of roughly $2m$ buckets and rehashes all $n$ active entries. Which statement accurately characterizes the time complexity of `put(k, v)`?

- [ ] A. Every individual `put` call executes in strict worst-case $O(1)$ time, including calls that trigger table resizing.
- [ ] B. The specific `put` call triggering a resize incurs **$O(n)$ worst-case time**, but because at least $\Omega(n)$ cheap $O(1)$ insertions must occur between consecutive geometric doublings, the **amortized expected cost per insertion remains $O(1)$**.
- [ ] C. Rehashing executes in $O(1)$ time by copying the raw memory block (`memcpy`) of the old array into the first half of the new $2m$ array.
- [ ] D. Geometric table doubling degrades amortized insertion complexity to $O(\log n)$.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- **Why `memcpy` cannot be used:** Bucket indices depend directly on the current modulus ($h_1(k) \bmod m' \neq h_1(k) \bmod m$). A key mapped to bucket $3$ when $m = 11$ may relocate to bucket $14$ when $m' = 23$. Every active entry must be visited and re-indexed individually into the new buffer, costing $\Theta(n)$ on resize steps.
- **Amortized $O(1)$ guarantee:** Reaching capacity $n$ from the previous resize at $n / 2$ required at least $n / 2$ ordinary $O(1)$ insertions. Charging a small constant credit per insertion pays for the $\Theta(n)$ rehash work in full, maintaining $O(1)$ amortized expected insertion cost.

</details>

---

### Quiz 12. CPython's Compact `dict` Architecture and Insertion-Order Guarantee
Introduced in CPython 3.6 and elevated to a formal Python language specification guarantee in **Python 3.7+**, what structural property characterizes Python's built-in `dict`?

- [ ] A. `dict` maintains keys sorted in ascending order using an internal Red-Black Tree (similar to C++ `std::map`).
- [ ] B. `dict` decouples storage into **two arrays**: a compact sparse index table `dk_indices` (using 1-, 2-, 4-, or 8-byte signed integers) and a dense `dk_entries` array appended strictly in arrival sequence — thereby **deterministically preserving insertion order**, cutting memory footprint by 30%–40%, and accelerating iteration via CPU cache locality.
- [ ] C. CPython implements `dict` using singly linked list Separate Chaining.
- [ ] D. Overwriting the value of an already existing key (`d[existing_key] = new_val`) moves that key to the very end of the iteration order.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- Prior to Python 3.6, CPython's `dict` allocated a single sparse array of 24-byte `PyDictKeyEntry` structs (on 64-bit platforms) kept at least $1/3$ empty, wasting RAM and scrambling iteration order according to hash codes.
- **Compact `dict` (designed by Raymond Hettinger):**
  1. `dk_indices`: A tiny open-addressed hash table storing integer offsets (just 1 byte per slot when $m \le 128$) into `dk_entries`.
  2. `dk_entries`: A contiguous dense array appending `(me_hash, me_key, me_value)` records sequentially as keys arrive.
- Subtle invariant: Updating an existing key (`d[k] = v2`) updates `me_value` in place without altering its position in `dk_entries` (only deleting and re-inserting `k` moves it to the end).

</details>

---

---

# Part 2: Theoretical & Analytical Problems

## Problem T1. Full Hand-Trace of 4 Collision Resolution Schemes & Probe Counting

### Problem Statement
Consider an initially empty hash table of prime capacity $m = 11$ with primary hash function $h_1(k) = k \bmod 11$. Insert the following sequence of $n = 8$ keys in exact arrival order:
$$K = [22,\; 1,\; 13,\; 11,\; 24,\; 33,\; 18,\; 42]$$

Trace every insertion step-by-step, depict the final table state, and compute the **total number of probes** (counting each array slot inspection in Open Addressing, or 1 bucket-head access plus each chain-node key comparison when checking uniqueness before tail-appending in Separate Chaining, as 1 probe) under all four collision resolution schemes:
1. **Separate Chaining** — scanning the target bucket chain to verify uniqueness before appending the new key at the end of the bucket's linked list.
2. **Linear Probing:** $h(k, i) = (h_1(k) + i) \bmod 11$.
3. **Quadratic Probing:** $h(k, i) = (h_1(k) + i^2) \bmod 11$.
4. **Double Hashing:** $h(k, i) = (h_1(k) + i \cdot h_2(k)) \bmod 11$ with secondary hash $h_2(k) = 7 - (k \bmod 7)$.

Finally, compare the collision probe counts across all four methods and explain how the trace empirically demonstrates primary vs. secondary clustering.

<details>
<summary><strong>Detailed Solution</strong></summary>

### Precomputation Table of Hash Values

| Order | Key $k$ | $h_1(k) = k \bmod 11$ | $k \bmod 7$ | $h_2(k) = 7 - (k \bmod 7)$ |
|:---:|:---:|:---:|:---:|:---:|
| 1 | `22` | `0` | `1` | `6` |
| 2 | `1` | `1` | `1` | `6` |
| 3 | `13` | `2` | `6` | `1` |
| 4 | `11` | `0` | `4` | `3` |
| 5 | `24` | `2` | `3` | `4` |
| 6 | `33` | `0` | `5` | `2` |
| 7 | `18` | `7` | `4` | `3` |
| 8 | `42` | `9` | `0` | `7` |

---

### 1. Separate Chaining
Each `put(k)` accesses bucket `buckets[h1(k)]` (1 bucket probe) and traverses existing nodes in that bucket chain to check for duplicate keys before appending:
- Insert `22` ($h_1 = 0$): bucket `0` empty $\to$ 1 bucket access + 0 node comparisons = **1 probe**. `B[0]: [22]`.
- Insert `1` ($h_1 = 1$): bucket `1` empty $\to$ **1 probe**. `B[1]: [1]`.
- Insert `13` ($h_1 = 2$): bucket `2` empty $\to$ **1 probe**. `B[2]: [13]`.
- Insert `11` ($h_1 = 0$): bucket `0` holds `[22]` $\to$ 1 bucket access + 1 node comparison (`22`) = **2 probes**. `B[0]: [22 -> 11]`.
- Insert `24` ($h_1 = 2$): bucket `2` holds `[13]` $\to$ 1 bucket access + 1 node comparison (`13`) = **2 probes**. `B[2]: [13 -> 24]`.
- Insert `33` ($h_1 = 0$): bucket `0` holds `[22, 11]` $\to$ 1 bucket access + 2 node comparisons (`22, 11`) = **3 probes**. `B[0]: [22 -> 11 -> 33]`.
- Insert `18` ($h_1 = 7$): bucket `7` empty $\to$ **1 probe**. `B[7]: [18]`.
- Insert `42` ($h_1 = 9$): bucket `9` empty $\to$ **1 probe**. `B[9]: [42]`.

**Final Bucket State (Separate Chaining):**
```text
Bucket 0: [22] -> [11] -> [33] -> None
Bucket 1: [1]  -> None
Bucket 2: [13] -> [24] -> None
Bucket 7: [18] -> None
Bucket 9: [42] -> None
(Buckets 3, 4, 5, 6, 8, 10: None)
```
- **Total Probes:** $1 + 1 + 1 + 2 + 2 + 3 + 1 + 1 = \mathbf{12}$ probes (including **4 chain-collision node comparisons**).

---

### 2. Linear Probing: $h(k, i) = (h_1(k) + i) \bmod 11$

| Key $k$ | $h_1(k)$ | Probe Sequence Inspected | Target Slot | Total Probes | Collision Steps ($i$) |
|:---:|:---:|:---|:---:|:---:|:---:|
| `22` | `0` | `0` (empty) | `0` | 1 | 0 |
| `1` | `1` | `1` (empty) | `1` | 1 | 0 |
| `13` | `2` | `2` (empty) | `2` | 1 | 0 |
| `11` | `0` | `0` (busy: 22) $\to$ `1` (busy: 1) $\to$ `2` (busy: 13) $\to$ `3` (empty) | `3` | 4 | 3 |
| `24` | `2` | `2` (busy: 13) $\to$ `3` (busy: 11) $\to$ `4` (empty) | `4` | 3 | 2 |
| `33` | `0` | `0` $\to$ `1` $\to$ `2` $\to$ `3` $\to$ `4` (all busy) $\to$ `5` (empty) | `5` | 6 | 5 |
| `18` | `7` | `7` (empty) | `7` | 1 | 0 |
| `42` | `9` | `9` (empty) | `9` | 1 | 0 |

**Final Array State (Linear Probing):**
```text
Index: |  0 |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 | 10 |
Key:   | 22 |  1 | 13 | 11 | 24 | 33 | -- | 18 | -- | 42 | -- |
```
- **Total Probes:** $1 + 1 + 1 + 4 + 3 + 6 + 1 + 1 = \mathbf{18}$ probes (including **10 collision probes**).

---

### 3. Quadratic Probing: $h(k, i) = (h_1(k) + i^2) \bmod 11$

| Key $k$ | $h_1(k)$ | Probe Sequence Inspected ($+0, +1, +4, +9, \dots$) | Target Slot | Total Probes | Collision Steps ($i$) |
|:---:|:---:|:---|:---:|:---:|:---:|
| `22` | `0` | `0` (empty) | `0` | 1 | 0 |
| `1` | `1` | `1` (empty) | `1` | 1 | 0 |
| `13` | `2` | `2` (empty) | `2` | 1 | 0 |
| `11` | `0` | `0` (busy: 22) $\to$ `(0+1)=1` (busy: 1) $\to$ `(0+4)=4` (empty) | `4` | 3 | 2 |
| `24` | `2` | `2` (busy: 13) $\to$ `(2+1)=3` (empty) | `3` | 2 | 1 |
| `33` | `0` | `0` (busy: 22) $\to$ `1` (busy: 1) $\to$ `4` (busy: 11) $\to$ `(0+9)=9` (empty) | `9` | 4 | 3 |
| `18` | `7` | `7` (empty) | `7` | 1 | 0 |
| `42` | `9` | `9` (busy: 33) $\to$ `(9+1)=10` (empty) | `10` | 2 | 1 |

**Final Array State (Quadratic Probing):**
```text
Index: |  0 |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 | 10 |
Key:   | 22 |  1 | 13 | 24 | 11 | -- | -- | 18 | -- | 33 | 42 |
```
- **Total Probes:** $1 + 1 + 1 + 3 + 2 + 4 + 1 + 2 = \mathbf{15}$ probes (including **7 collision probes**).

---

### 4. Double Hashing: $h(k, i) = (h_1(k) + i \cdot h_2(k)) \bmod 11$

| Key $k$ | $h_1(k)$ | $h_2(k)$ | Probe Sequence Inspected | Target Slot | Total Probes | Collision Steps ($i$) |
|:---:|:---:|:---:|:---|:---:|:---:|:---:|
| `22` | `0` | `6` | `0` (empty) | `0` | 1 | 0 |
| `1` | `1` | `6` | `1` (empty) | `1` | 1 | 0 |
| `13` | `2` | `1` | `2` (empty) | `2` | 1 | 0 |
| `11` | `0` | `3` | `0` (busy: 22) $\to$ `(0+3)=3` (empty) | `3` | 2 | 1 |
| `24` | `2` | `4` | `2` (busy: 13) $\to$ `(2+4)=6` (empty) | `6` | 2 | 1 |
| `33` | `0` | `2` | `0` (busy: 22) $\to$ `(0+2)=2` (busy: 13) $\to$ `(0+4)=4` (empty) | `4` | 3 | 2 |
| `18` | `7` | `3` | `7` (empty) | `7` | 1 | 0 |
| `42` | `9` | `7` | `9` (empty) | `9` | 1 | 0 |

**Final Array State (Double Hashing):**
```text
Index: |  0 |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 | 10 |
Key:   | 22 |  1 | 13 | 11 | 33 | -- | 24 | 18 | -- | 42 | -- |
```
- **Total Probes:** $1 + 1 + 1 + 2 + 2 + 3 + 1 + 1 = \mathbf{12}$ probes (only **4 collision probes**!).

---

### 5. Architectural Synthesis
- **Linear Probing (18 probes / 10 collisions):** Exhibits severe **Primary Clustering** — although `22`, `1`, and `13` had distinct home buckets (`0, 1, 2`), they fused into a contiguous block; subsequent arrivals `11`, `24`, and `33` snowballed that block into a 6-slot cluster `[0..5]`, forcing `33` to endure 6 probes.
- **Quadratic Probing (15 probes / 7 collisions):** Breaks primary clustering via quadratic strides $+1, +4, +9$, yet the three keys sharing $h_1 = 0$ (`22, 11, 33`) still march identically down `0 -> 1 -> 4 -> 9` (**Secondary Clustering**).
- **Double Hashing (12 probes / 4 collisions):** Even though `22`, `11`, and `33` all start at bucket `0`, their distinct key-dependent strides $h_2(22)=6, h_2(11)=3, h_2(33)=2$ scatter them along divergent trajectories, matching Separate Chaining's minimal collision count without allocating a single linked-list pointer!

</details>

---

## Problem T2. Tracing `_TOMBSTONE` Lazy Deletion & Slot Recycling in Linear Probing

### Problem Statement
Consider a Linear Probing hash table of capacity $m = 11$ ($h_1(k) = k \bmod 11$) after inserting the 6 key-value pairs `(22, "A")`, `(1, "B")`, `(13, "C")`, `(11, "D")`, `(24, "E")`, and `(33, "F")`, producing the key array:
```text
Index: |  0 |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 | 10 |
Key:   | 22 |  1 | 13 | 11 | 24 | 33 |None|None|None|None|None|
```

1. **Failure Proof of Naive `None` Deletion:** Prove that if `remove(11)` naively sets `table[3] = None`, executing (a) `get(33)` and (b) `put(33, "F_NEW")` breaks two fundamental invariants of the Map ADT.
2. **Exact `_TOMBSTONE` Trace & Recycling Rule:** Starting again from the 6-element table above, trace the following 4 operations sequentially using a `_TOMBSTONE` sentinel:
   - Operation 1: `remove(11)`
   - Operation 2: `remove(24)`
   - Operation 3: `put(33, "F_UPDATED")`
   - Operation 4: `put(44, "G_NEW")` *(note that $44 \bmod 11 = 0$)*  
   Explain rigorously why Operation 3 **must not** halt and insert at the first encountered tombstone (slot `3`), whereas Operation 4 **successfully recycles** slot `3`! Show the final array state and state the exact probe count of Operation 3 and Operation 4.

<details>
<summary><strong>Detailed Solution</strong></summary>

### 1. Proving the Two Fatal Bugs of Naive `None` Deletion
If `remove(11)` sets `table[3] = None`, the key array becomes `[22, 1, 13, None, 24, 33, None, ...]`.
- **(a) False-Negative Lookup Failure on `get(33)`:**
  - $h_1(33) = 33 \bmod 11 = 0$.
  - `get(33)` inspects slot `0` (`22 != 33`) $\to$ slot `1` (`1 != 33`) $\to$ slot `2` (`13 != 33`) $\to$ slot `3` (`None`).
  - Encountering `None` signals the end of the probe chain, causing `get(33)` to falsely report key `33` absent even though `(33, "F")` sits intact at slot `5`! **Violates Lookup Completeness.**
- **(b) Duplicate-Key Corruption on `put(33, "F_NEW")`:**
  - Probing from slot `0` stops immediately upon seeing `None` at slot `3` and writes a new entry `(33, "F_NEW")` into slot `3`!
  - The table now contains **two distinct entries for the same key `33`** at slot `3` (`"F_NEW"`) and slot `5` (`"F"`). Later deleting `33` removes slot `3` and resurrects the stale value `"F"` at slot `5`! **Violates the Map ADT Key Uniqueness Invariant.**

---

### 2. Exact Execution Trace with `_TOMBSTONE` (Denoted `TOMB`)

- **After Operation 1 (`remove(11)`) and Operation 2 (`remove(24)`):**
  - Slots `3` and `4` are replaced with `TOMB`:
  ```text
  Index: |  0 |  1 |  2 |  3   |  4   |  5 |  6   | ...
  Key:   | 22 |  1 | 13 | TOMB | TOMB | 33 | None | ...
  ```

- **Operation 3: `put(33, "F_UPDATED")` ($h_1(33) = 0$)**
  - Initialize `first_tombstone = -1`.
  - Probe 1 (slot `0`): `22 != 33` $\to$ advance.
  - Probe 2 (slot `1`): `1 != 33` $\to$ advance.
  - Probe 3 (slot `2`): `13 != 33` $\to$ advance.
  - Probe 4 (slot `3`): encounters `TOMB`. Since `first_tombstone == -1`, record `first_tombstone = 3`, **but DO NOT stop — continue probing** to verify whether key `33` already resides further down the chain!
  - Probe 5 (slot `4`): encounters `TOMB` (`first_tombstone` remains `3`, advance).
  - Probe 6 (slot `5`): matches existing key `33`! **Overwrite value in-place at slot `5`** to `"F_UPDATED"` and return immediately without touching `first_tombstone`.
  - $\implies$ **6 probes**, strictly preserving key uniqueness at slot `5`.

- **Operation 4: `put(44, "G_NEW")` ($h_1(44) = 44 \bmod 11 = 0$)**
  - Initialize `first_tombstone = -1`.
  - Probes 1–3 inspect slots `0` (`22`), `1` (`1`), `2` (`13`).
  - Probe 4 (slot `3`): encounters `TOMB` $\to$ record `first_tombstone = 3`, advance.
  - Probe 5 (slot `4`): encounters `TOMB` $\to$ advance.
  - Probe 6 (slot `5`): `33 != 44` $\to$ advance.
  - Probe 7 (slot `6`): encounters truly virgin **`None`**. This proves with $100\%$ certainty that key `44` does not exist anywhere in the table!
  - Rather than expanding the cluster into slot `6`, `put` **recycles `first_tombstone = 3`**, writing `(44, "G_NEW")` into slot `3` and decrementing the tombstone counter by $1$!
  - $\implies$ **7 probes**.

- **Final Array State after all 4 operations:**
  ```text
  Index: |  0 |  1 |  2 |  3    |  4   |  5          |  6   |  7   |  8   |  9   | 10   |
  Key:   | 22 |  1 | 13 | 44    | TOMB | 33          | None | None | None | None | None |
  Value: |"A" |"B" |"C" |"G_NEW"| None |"F_UPDATED"  | None | None | None | None | None |
  ```

</details>

---

## Problem T3. Custom Hashable Python Classes & Silent Data Corruption from Key Mutation

### Problem Statement
1. In Python 3, what happens if a custom class defines `__eq__` without defining `__hash__`? Why does the Python language enforce this default behavior?
2. Examine the following banking registry snippet:
   ```python
   class BrokenAccountKey:
       def __init__(self, account_id: int) -> None:
           self.account_id = account_id

       def __eq__(self, other: object) -> bool:
           return isinstance(other, BrokenAccountKey) and self.account_id == other.account_id

       def __hash__(self) -> int:
           return hash(self.account_id)

   key = BrokenAccountKey(1001)
   vip_registry = {key: "Diamond Tier"}
   key.account_id = 1002
   ```
   Explain the exact boolean result returned by each of the following three expressions immediately after executing `key.account_id = 1002` (given that a newly allocated CPython `dict` starts with index table capacity $m = 8$):
   - Expression (i): `key in vip_registry`
   - Expression (ii): `BrokenAccountKey(1001) in vip_registry`
   - Expression (iii): `key in list(vip_registry.keys())`
3. Refactor this class into a production-grade, immutable `AccountKey` implementation satisfying Python's hashability contract (enforcing read-only attributes, canonical normalization at construction, and memory optimization via `__slots__`).

<details>
<summary><strong>Detailed Solution</strong></summary>

### 1. Why Defining `__eq__` Alone Implicitly Sets `__hash__ = None` in Python 3
- Whenever a class overrides `__eq__` without explicitly defining `__hash__`, Python 3 automatically binds **`__hash__ = None`**, making instances unhashable (`TypeError: unhashable type`).
- **Safety Rationale:** The default `object.__hash__` hashes an instance's **memory identity (`id(self)`)**. If Python retained identity-based hashing while `__eq__` compared value equality, two distinct instances `a` and `b` with identical field values would satisfy `a == b` while having `hash(a) != hash(b)` — **directly violating the fundamental hashability contract!**

---

### 2. Diagnosing the "Zombie Entry" Bug After `key.account_id = 1002`
A newly created CPython `dict` allocates an 8-slot index table `dk_indices` ($m = 8$, bitmask `mask = 7`, initial slot `hash(k) & 7`):
- At insertion (`account_id = 1001`): `hash(1001) = 1001`, placing the entry at index slot `1001 & 7 = 1`. `dk_entries[0]` stores `(me_hash = 1001, me_key = <ref to key>, me_value = "Diamond Tier")` and `dk_indices[1] = 0`.
- After mutating `key.account_id = 1002` in place:
  - **(i) `key in vip_registry` $\to$ evaluates to `False`!**  
    `hash(key)` now recomputes to `1002`, probing bucket `1002 & 7 = 2`. Slot `2` in `dk_indices` is `DKIX_EMPTY`, so `dict` immediately returns `False`!
  - **(ii) `BrokenAccountKey(1001) in vip_registry` $\to$ also evaluates to `False`!**  
    Its hash is `1001`, which correctly lands on bucket `1` and inspects `dk_entries[0]` (`me_hash == 1001`). Python then verifies equality `me_key == BrokenAccountKey(1001)`. However, `me_key` points to `key`, whose `account_id` is now `1002` (`1002 != 1001`), so equality fails and returns `False`!
  - **(iii) `key in list(vip_registry.keys())` $\to$ evaluates to `True`!**  
    Iterating over `.keys()` scans the dense `dk_entries` array sequentially without hashing, finding `key` at position `0` (`key is key` $\implies$ `True`).  
  $\implies$ The entry has become a **corrupted zombie record**: permanently trapped inside `vip_registry` yet unreachable by hash lookup under either its old or new key!

---

### 3. Production-Grade Immutable `AccountKey` Implementation

```python
class AccountKey:
    """Immutable composite key strictly upholding Python's __hash__ & __eq__ contract."""
    __slots__ = ("_branch_code", "_account_id")

    def __init__(self, branch_code: str, account_id: int) -> None:
        # Normalize fields canonically at construction time
        object.__setattr__(self, "_branch_code", branch_code.strip().upper())
        object.__setattr__(self, "_account_id", int(account_id))

    @property
    def branch_code(self) -> str:
        return self._branch_code

    @property
    def account_id(self) -> int:
        return self._account_id

    def __setattr__(self, name: str, value: object) -> None:
        raise AttributeError("AccountKey is immutable and cannot be modified after creation!")

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, AccountKey):
            return NotImplemented
        return (
            self._branch_code == other._branch_code
            and self._account_id == other._account_id
        )

    def __hash__(self) -> int:
        # Hash the exact tuple of fields compared in __eq__
        return hash((self._branch_code, self._account_id))

    def __repr__(self) -> str:
        return f"AccountKey({self._branch_code!r}, {self._account_id})"
```
*(Engineering Note: In modern Python 3.10+, `@dataclass(frozen=True, slots=True)` automatically synthesizes value-based `__eq__`, `__hash__`, immutability guards, and `__slots__`).*

</details>

---

## Problem T4. Amortized $O(1)$ Complexity Proof for Dynamic Table Doubling & Rehashing

### Problem Statement
Consider a dynamic hash table initialized with capacity $m_0 = 1$ (for algebraic simplicity) that doubles its bucket array ($m \leftarrow 2m$) and rehashes all active entries whenever an insertion would push the load factor past $\alpha_{\max} = 1.0$ (i.e., resizing occurs when inserting element $2, 3, 5, 9, \dots, 2^k + 1$ after capacities $1, 2, 4, 8, \dots, 2^k$ become full).

Assume under the Simple Uniform Hashing Assumption (SUHA) that writing a single entry into a table with $\alpha \le 1$ costs $1$ normalized unit of expected time.
1. Using the **Aggregate Method**, derive an upper bound on the total expected cost $T(N)$ of executing $N$ consecutive insertions into an empty table, and deduce the amortized expected cost per insertion.
2. Using the **Accounting (Banker's) Method**, specify the exact constant amortized token charge $\hat{c}$ per insertion required to ensure accumulated credit always covers every future rehash event without ever running a negative balance.
3. Prove that if **geometric doubling** ($m \leftarrow 2m$) is replaced by **arithmetic constant-increment resizing** ($m \leftarrow m + C$ for a fixed constant $C = 100$), the amortized cost per insertion degrades to $\Theta(N)$.

<details>
<summary><strong>Detailed Solution</strong></summary>

### 1. Proof via the Aggregate Method
Consider $N$ consecutive distinct-key insertions indexed $i = 1, 2, \dots, N$:
- **Baseline Insertion Work:** Each of the $N$ insertions spends $1$ unit placing the new key into the current table, totaling $N$ units.
- **Rehashing Work:** A table-doubling rehash triggers immediately prior to insertion $i = 2^j + 1$ for each $j = 0, 1, \dots, \lfloor \log_2(N - 1) \rfloor$ (for $N \ge 2$), relocating all $2^j$ existing elements into the newly allocated array of size $2^{j+1}$ at a cost of $2^j$ units.
- Summing the geometric series bounds total cost across all $N$ operations:
  $$T(N) = N + \sum_{j=0}^{\lfloor \log_2(N-1) \rfloor} 2^j = N + \left(2^{\lfloor \log_2(N-1) \rfloor + 1} - 1\right) < N + 2N = 3N$$
- Dividing total work by $N$ operations yields the amortized cost per insertion:
  $$T_{\text{amortized}} = \frac{T(N)}{N} < \frac{3N}{N} = 3 = O(1)$$

---

### 2. Proof via the Accounting (Banker's) Method
Charge every `put` operation a fixed amortized fee of **$\hat{c} = 3$ tokens**:
- **1 token** immediately pays for inserting the new element itself.
- **2 tokens** are deposited as stored credit directly onto that newly inserted element.

**Verifying Non-Negative Credit Invariant at Every Rehash:**
- Immediately after resizing to capacity $m$, the table contains $m / 2$ older elements (carrying $0$ tokens, having just spent their savings on that resize) and has $m / 2$ free slots remaining before the next resize.
- Before capacity $m$ fills up to trigger the next doubling to $2m$, strictly **$m / 2$ new elements** must be inserted.
- Each of those $m / 2$ new arrivals deposits $2$ tokens, accumulating a total credit reserve of:
  $$\text{Total Saved Credit} = \frac{m}{2} \times 2 = m \text{ tokens}$$
- Those $m$ tokens **pay in full ($100\%$)** for rehashing all $m$ elements (both the $m / 2$ older items and the $m / 2$ newer items) into the capacity-$2m$ array! Because the credit balance never drops below zero, the amortized insertion cost is bounded by $\hat{c} = 3 = O(1)$.

---

### 3. Asymptotic Collapse Under Arithmetic Resizing ($m \leftarrow m + C$)
If table capacity grows by a constant additive increment $C$ ($m = C, 2C, 3C, \dots, kC$ where $k = \lfloor (N-1)/C \rfloor$), rehashes occur every $C$ insertions and form an **arithmetic series**:
$$T_{\text{linear}}(N) = N + \sum_{j=1}^{k} (j \cdot C) = N + C \cdot \frac{k(k + 1)}{2} = \Theta\left(N + \frac{N^2}{C}\right) = \Theta(N^2)$$
Dividing by $N$ insertions reveals catastrophic degradation from $O(1)$ to linear time per insertion:
$$T_{\text{amortized}} = \frac{\Theta(N^2)}{N} = \Theta(N)$$
Hence all production hash tables (CPython `dict`, Java `HashMap`, Rust `HashMap`) rely strictly on **multiplicative geometric growth**.

</details>

---

## Problem T5. Architectural Trade-Offs: Hash Table vs. Balanced BST (AVL / Red-Black Tree)

### Problem Statement
Both **Hash Tables** and **Self-Balancing Binary Search Trees (AVL Trees / Red-Black Trees)** serve as foundational engines implementing the **Map / Dictionary ADT** in large-scale systems.

1. Construct a rigorous side-by-side comparison across 6 engineering dimensions: (i) Expected time complexity of `get`/`put`/`remove`, (ii) Worst-case per-operation latency, (iii) Mathematical requirements on key type $k$, (iv) Sorted iteration & `min`/`max` queries, (v) Range queries `range_query(k1, k2)`, and (vi) Resilience against adversarial *Hash-Flooding DoS* attacks & strict real-time tail-latency SLAs.
2. **Hybrid System Architecture Problem:** You are architecting an **In-Memory Stock Exchange Limit Order Book** processing $500{,}000$ events/second under three core requirements:
   - **Operation A:** Cancel or amend an active limit order instantaneously given only its unique string `order_id` (e.g., `"ORD-9823412"`).
   - **Operation B:** Continuously retrieve the highest buy price (*Best Bid* — `max`) and lowest sell price (*Best Ask* — `min`) for order matching.
   - **Operation C:** Export a Market Depth snapshot listing all active price levels within `[P_low, P_high]`.  
   Design a hybrid data structure combining a Hash Table, Balanced BSTs, and FIFO Doubly Linked Lists that optimizes all three operations simultaneously, stating the exact time complexity of each operation.

<details>
<summary><strong>Detailed Solution</strong></summary>

### 1. Architectural Comparison Matrix: Hash Table vs. Balanced BST

| Engineering Dimension | Hash Table | Self-Balancing BST (AVL / Red-Black Tree) |
|:---|:---|:---|
| **1. Expected Time (`get`/`put`/`remove`)** | **$O(1)$** (amortized for `put`) — unbeatable for exact-key lookups. | **$O(\log n)$** — incurs $\Theta(\log n)$ pointer dereferences and key comparisons. |
| **2. Worst-Case Single-Operation Time** | **$O(n)$** under full-bucket collision clustering or during a full-table rehash pause. | **Strict deterministic $O(\log n)$** on every operation; zero global resizing pauses. |
| **3. Key Type Requirement** | Requires only **Hashability & Equality** (`__hash__` and `==`); works naturally on unordered keys (UUIDs, composite tuples). | Requires a **Strict Total Ordering** (`<`, `>`). |
| **4. Ordered Traversal & `min`/`max`** | Unordered: finding `min`/`max` scans the table in **$O(n + m)$**; sorted export costs **$O(n \log n)$**. | Native: In-order traversal yields sorted order in **$O(n)$**; `min`/`max` costs **$O(\log n)$** (or $O(1)$ with cached extreme pointers). |
| **5. Range Queries `[k1, k2]`** | Inefficient: requires a full table scan in **$O(n + m)$** time. | Optimal: locates `k1` and streams the $s$ matching keys in **$O(\log n + s)$** time. |
| **6. Adversarial Hash-DoS Resilience & Real-Time Tail Latency** | Vulnerable to $O(n^2)$ *Hash-Flooding DoS* if using unseeded public hash functions (mitigated in Python via keyed **SipHash-1-3** with per-process random seeds). | Completely immune to hash-collision attacks; guarantees predictable $O(\log n)$ P99.99 tail latency. |

---

### 2. Hybrid Limit Order Book Architecture

Neither structure alone satisfies all three workloads: a pure Hash Table cannot find *Best Bid/Ask* or answer price-band queries efficiently, whereas a pure Balanced BST keyed by `price` cannot locate an arbitrary `order_id` for cancellation without an $O(n)$ scan.

**Production Three-Tier Cross-Linked Design:**
1. **Two Balanced BSTs Indexing Active Price Levels (`bid_tree` and `ask_tree`):**
   - Each tree node represents a distinct `price` level, storing total aggregated volume at that price and a **FIFO Doubly Linked List** of `OrderNode` objects enforcing strict *Price-Time Priority*.
   - Maintain cached pointers directly to the maximum node of `bid_tree` (*Best Bid*) and minimum node of `ask_tree` (*Best Ask*).
2. **One Hash Map Indexing Individual Orders (`order_map: HashMap[order_id -> OrderNode]`):**
   - Maps each `order_id` directly to the exact `OrderNode` memory reference residing inside its price level's Doubly Linked List!

```text
order_map (Hash Table)                  ask_tree / bid_tree (Balanced BST keyed by price)
+--------------------+                  +-------------------+
| "ORD-982"  --------+-----+            | Price: 24,800 VND |
| "ORD-985"  --+     |     |            | FIFO Doubly LL:   |
+--------------+-----+     +----------> | [Head] <-> [Order 982] <-> [Order 985] <-> [Tail]
               +----------------------> |                     ^                  |
                                        +---------------------+------------------+
```

**Resulting Operational Complexities:**
- **Operation A — Cancel / Amend Order by `order_id`:**
  1. Lookup `node = order_map.get(order_id)` in **$O(1)$ expected time**.
  2. Unlink `node` from its price level's Doubly Linked List via `prev`/`next` pointers in **strict $O(1)$ time**.
  3. Only if that price level's queue becomes completely empty, remove the price node from the Balanced BST in **$O(\log P)$ time** (where $P$ is the number of distinct active price levels, typically $P \ll N$ total orders!).
- **Operation B — Retrieve *Best Bid / Best Ask* & Match Front Order:** **$O(1)$** via cached extreme pointers (incurring $O(\log P)$ only when an entire price level is exhausted).
- **Operation C — Market Depth Range Query `[P_low, P_high]`:** Answered via BST range traversal in **$O(\log P + s)$** time for $s$ returned price levels.

</details>

---

---

# Part 3: Core Data Structures & Operations (Fundamental ADT Implementations)

This section builds core systems-engineering mastery: **implementing both canonical hash table paradigms and polynomial rolling hash algorithms completely from scratch**, without relying on Python's built-in `dict` or `set`.

---

## Problem C01. Design HashSet & HashMap using Separate Chaining with Dynamic Resizing

- **Difficulty:** 🟢 Easy / 🟡 Medium (Comprehensive Core Implementation)
- **Problem ID:** LeetCode 705 & LeetCode 706 | GfG: Separate Chaining in Hashing
- **Practice Links:**
  - [LeetCode #705 – Design HashSet](https://leetcode.com/problems/design-hashset/)
  - [LeetCode #706 – Design HashMap](https://leetcode.com/problems/design-hashmap/)
  - [GeeksforGeeks – Separate Chaining in Hashing](https://www.geeksforgeeks.org/problems/separate-chaining-in-hashing-1587115621/1)

### Problem Description
Without using any built-in hash table libraries (`dict`, `set`), implement both set and map containers from scratch using **Separate Chaining** with singly linked bucket lists and **dynamic geometric resizing** triggered whenever load factor $\alpha = n / m > 0.75$:
1. `MyHashSet`: supporting `add(key)`, `remove(key)`, and `contains(key) -> bool`.
2. `MyHashMap`: supporting `put(key, value)` (insert or overwrite if `key` exists), `get(key) -> int` (return `-1` if absent), and `remove(key)`.

**Example:**
```text
hashMap = MyHashMap()
hashMap.put(1, 10)
hashMap.put(2, 20)
hashMap.get(1)      -> 10
hashMap.get(3)      -> -1
hashMap.put(2, 200) -> overwrites key 2
hashMap.get(2)      -> 200
hashMap.remove(2)
hashMap.get(2)      -> -1
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Design Mechanics
- Each slot `self._buckets[idx]` points to the head of a singly linked chain of lightweight `__slots__`-optimized nodes.
- On `add` / `put`: scan the bucket chain at `idx = hash(key) % capacity` first to check whether `key` already exists (updating `val` in-place for `MyHashMap`). Only if absent do we prepend a new node at the bucket head in $O(1)$ time.
- When $\alpha = \text{size} / \text{capacity} > 0.75$: double `capacity` and **relink existing node objects directly in-place** across the new bucket array, avoiding zero unnecessary heap node allocations!

```python
class _SetNode:
    __slots__ = ("key", "next")

    def __init__(self, key: int, next_node=None) -> None:
        self.key = key
        self.next = next_node


class MyHashSet:
    """From-scratch Separate Chaining HashSet with amortized O(1) dynamic resizing."""

    def __init__(self, initial_capacity: int = 16, max_load_factor: float = 0.75) -> None:
        self._capacity = initial_capacity
        self._size = 0
        self._max_load = max_load_factor
        self._buckets: list[_SetNode | None] = [None] * self._capacity

    def _hash(self, key: int) -> int:
        return hash(key) % self._capacity

    def _rehash(self) -> None:
        old_buckets = self._buckets
        self._capacity *= 2
        self._buckets = [None] * self._capacity

        # Relink existing nodes in-place into the expanded bucket array
        for head in old_buckets:
            curr = head
            while curr is not None:
                nxt = curr.next
                new_idx = self._hash(curr.key)
                curr.next = self._buckets[new_idx]
                self._buckets[new_idx] = curr
                curr = nxt

    def add(self, key: int) -> None:
        idx = self._hash(key)
        curr = self._buckets[idx]
        while curr is not None:
            if curr.key == key:
                return  # Key already present; preserve set uniqueness
            curr = curr.next

        self._buckets[idx] = _SetNode(key, self._buckets[idx])
        self._size += 1
        if self._size / self._capacity > self._max_load:
            self._rehash()

    def remove(self, key: int) -> None:
        idx = self._hash(key)
        curr = self._buckets[idx]
        prev = None
        while curr is not None:
            if curr.key == key:
                if prev is None:
                    self._buckets[idx] = curr.next
                else:
                    prev.next = curr.next
                self._size -= 1
                return
            prev = curr
            curr = curr.next

    def contains(self, key: int) -> bool:
        idx = self._hash(key)
        curr = self._buckets[idx]
        while curr is not None:
            if curr.key == key:
                return True
            curr = curr.next
        return False


class _MapNode:
    __slots__ = ("key", "val", "next")

    def __init__(self, key: int, val: int, next_node=None) -> None:
        self.key = key
        self.val = val
        self.next = next_node


class MyHashMap:
    """From-scratch Separate Chaining HashMap with amortized O(1) dynamic resizing."""

    def __init__(self, initial_capacity: int = 16, max_load_factor: float = 0.75) -> None:
        self._capacity = initial_capacity
        self._size = 0
        self._max_load = max_load_factor
        self._buckets: list[_MapNode | None] = [None] * self._capacity

    def _hash(self, key: int) -> int:
        return hash(key) % self._capacity

    def _rehash(self) -> None:
        old_buckets = self._buckets
        self._capacity *= 2
        self._buckets = [None] * self._capacity

        for head in old_buckets:
            curr = head
            while curr is not None:
                nxt = curr.next
                new_idx = self._hash(curr.key)
                curr.next = self._buckets[new_idx]
                self._buckets[new_idx] = curr
                curr = nxt

    def put(self, key: int, value: int) -> None:
        idx = self._hash(key)
        curr = self._buckets[idx]
        while curr is not None:
            if curr.key == key:
                curr.val = value  # Overwrite existing key's value
                return
            curr = curr.next

        self._buckets[idx] = _MapNode(key, value, self._buckets[idx])
        self._size += 1
        if self._size / self._capacity > self._max_load:
            self._rehash()

    def get(self, key: int) -> int:
        idx = self._hash(key)
        curr = self._buckets[idx]
        while curr is not None:
            if curr.key == key:
                return curr.val
            curr = curr.next
        return -1

    def remove(self, key: int) -> None:
        idx = self._hash(key)
        curr = self._buckets[idx]
        prev = None
        while curr is not None:
            if curr.key == key:
                if prev is None:
                    self._buckets[idx] = curr.next
                else:
                    prev.next = curr.next
                self._size -= 1
                return
            prev = curr
            curr = curr.next
```

- **Time Complexity:** Under SUHA with $\alpha \le 0.75$, `get`, `contains`, and `remove` run in **expected $O(1)$ time**; `add` and `put` run in **amortized expected $O(1)$ time** ($O(n)$ during resize steps).
- **Space Complexity:** $\Theta(n + m) = \Theta(n)$.

</details>

---

## Problem C02. Design Open-Addressing HashMap with Linear Probing & Tombstone Deletion

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 706 (Open Addressing Variant) | GfG: Linear Probing in Hashing
- **Practice Links:**
  - [LeetCode #706 – Design HashMap](https://leetcode.com/problems/design-hashmap/)
  - [GeeksforGeeks – Linear Probing in Hashing](https://www.geeksforgeeks.org/problems/linear-probing-in-hashing-1587115620/1)

### Problem Description
Design `OpenAddressingHashMap` backed purely by two flat parallel arrays (`_keys` and `_vals`, with zero linked-list nodes) using **Linear Probing** $h(k, i) = (h_1(k) + i) \bmod m$ and **`_TOMBSTONE` Lazy Deletion**:
1. `put(key, value)`: Insert `(key, value)` or overwrite if `key` already exists. When encountering `_TOMBSTONE` markers along the probe chain, continue probing until locating `key` or `None`; if `key` is absent, **recycle the earliest encountered `_TOMBSTONE` slot**.
2. `get(key, default=-1)`: Retrieve the value mapped to `key` (stepping over `_TOMBSTONE` markers and halting on `None`).
3. `remove(key) -> bool`: Mark the matching slot with `_TOMBSTONE`, returning `True` if removed and `False` if absent.
4. `contains(key) -> bool` and `__len__() -> int`.
5. **Dynamic Rehashing & Tombstone Compaction:** Whenever the effective fill fraction `(size + tombstones) / capacity > 0.66`, automatically rehash all live entries into a fresh tombstone-free table (expanding capacity to `2 * capacity + 1` if `size / capacity > 0.5`, or maintaining current capacity to purge accumulated tombstones under deletion-heavy churn).

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Technical Mechanics
1. **Unique Identity Sentinel:** Allocate `_TOMBSTONE = object()` at class scope and test via pointer identity (`slot_key is self._TOMBSTONE`), avoiding collisions with arbitrary user keys while executing in a single C pointer comparison.
2. **Defending Against Tombstone Pollution:** Under long-running insert/delete churn, live `_size` may stay small while `_tombstones` gradually fills the array, eliminating `None` slots and degrading unsuccessful lookups to $O(m)$! Triggering `_rehash` on `(self._size + self._tombstones + 1) / self._capacity > self._max_fill` periodically purges tombstones and restores short probe chains.

```python
class OpenAddressingHashMap:
    """Flat-array Linear Probing HashMap with _TOMBSTONE recycling and compaction."""

    _TOMBSTONE = object()

    def __init__(self, initial_capacity: int = 11, max_fill_factor: float = 0.66) -> None:
        self._capacity = initial_capacity
        self._size = 0
        self._tombstones = 0
        self._max_fill = max_fill_factor
        self._keys: list[object] = [None] * self._capacity
        self._vals: list[object] = [None] * self._capacity

    def _hash(self, key: object) -> int:
        return hash(key) % self._capacity

    def _rehash(self, new_capacity: int) -> None:
        old_keys = self._keys
        old_vals = self._vals
        self._capacity = new_capacity
        self._keys = [None] * self._capacity
        self._vals = [None] * self._capacity
        self._size = 0
        self._tombstones = 0

        for k, v in zip(old_keys, old_vals):
            if k is not None and k is not self._TOMBSTONE:
                self.put(k, v)

    def put(self, key: object, value: object) -> None:
        # Expand or compact tombstones whenever active entries + tombstones exceed 0.66
        if (self._size + self._tombstones + 1) / self._capacity > self._max_fill:
            new_cap = (
                self._capacity * 2 + 1
                if self._size / self._capacity > 0.5
                else self._capacity
            )
            self._rehash(new_cap)

        start = self._hash(key)
        first_tombstone = -1

        for i in range(self._capacity):
            idx = (start + i) % self._capacity
            slot_key = self._keys[idx]

            if slot_key is None:
                # Key confirmed absent -> recycle earliest tombstone if one was seen
                target = first_tombstone if first_tombstone != -1 else idx
                if first_tombstone != -1:
                    self._tombstones -= 1
                self._keys[target] = key
                self._vals[target] = value
                self._size += 1
                return

            if slot_key is self._TOMBSTONE:
                if first_tombstone == -1:
                    first_tombstone = idx
            elif slot_key == key:
                # Existing key found downstream -> overwrite in place, do NOT insert at tombstone
                self._vals[idx] = value
                return

        if first_tombstone != -1:
            self._tombstones -= 1
            self._keys[first_tombstone] = key
            self._vals[first_tombstone] = value
            self._size += 1

    def get(self, key: object, default: object = -1) -> object:
        start = self._hash(key)
        for i in range(self._capacity):
            idx = (start + i) % self._capacity
            slot_key = self._keys[idx]
            if slot_key is None:
                return default
            if slot_key is not self._TOMBSTONE and slot_key == key:
                return self._vals[idx]
        return default

    def remove(self, key: object) -> bool:
        start = self._hash(key)
        for i in range(self._capacity):
            idx = (start + i) % self._capacity
            slot_key = self._keys[idx]
            if slot_key is None:
                return False
            if slot_key is not self._TOMBSTONE and slot_key == key:
                self._keys[idx] = self._TOMBSTONE
                self._vals[idx] = None  # Release value reference for Garbage Collection
                self._size -= 1
                self._tombstones += 1
                return True
        return False

    def contains(self, key: object) -> bool:
        start = self._hash(key)
        for i in range(self._capacity):
            idx = (start + i) % self._capacity
            slot_key = self._keys[idx]
            if slot_key is None:
                return False
            if slot_key is not self._TOMBSTONE and slot_key == key:
                return True
        return False

    def __len__(self) -> int:
        return self._size
```

- **Time Complexity:** Keeping effective fill factor $\le 0.66$ bounds expected probes by a small constant, yielding **expected $O(1)$** `get`, `remove`, and `contains`, and **amortized expected $O(1)$** `put` with excellent CPU L1/L2 cache spatial locality.
- **Space Complexity:** $\Theta(m) = \Theta(n)$ with zero per-node pointer allocation overhead.

</details>

---

## Problem C03. Polynomial Rolling Hash & Rabin-Karp Substring Search

- **Difficulty:** 🟡 Medium
- **Problem ID:** GfG: Search Pattern (Rabin-Karp Algorithm) | LeetCode 28
- **Practice Links:**
  - [GeeksforGeeks – Search Pattern (Rabin-Karp Algorithm)](https://www.geeksforgeeks.org/problems/search-pattern-rabin-karp-algorithm--141631/1)
  - [LeetCode #28 – Find the Index of the First Occurrence in a String](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/)

### Problem Description
Given a `text` string of length $n$ and a `pattern` string of length $m$ ($1 \le m \le n$), implement:
1. `polynomial_hash(s, base, mod)`: Evaluate the polynomial hash code of string $s$ via Horner's Rule modulo a large prime `mod` ($q = 10^9 + 7$).
2. `rabin_karp_search(text, pattern)`: Return a list of **all 0-based starting indices** $i$ where `pattern` occurs inside `text` using the **$O(1)$ sliding-window Rolling Hash** recurrence of the Rabin-Karp algorithm.

**Example:**
```text
Input:  text = "ABABDABACDABABCABAB", pattern = "ABAB"
Output: [0, 10, 15]
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Mathematical Derivation of the $O(1)$ Rolling Hash Transition
Define the polynomial hash of the length-$m$ window starting at index $i$ as:
$$H_i = \left(\sum_{j=0}^{m-1} \text{ord}(T[i + j]) \cdot b^{m - 1 - j}\right) \bmod q$$
Advancing the sliding window one position rightward from $i$ to $i + 1$ requires three constant-time algebraic steps:
1. **Subtract the outgoing leftmost character** $T[i]$ weighted by $b^{m-1}$: $(H_i - \text{ord}(T[i]) \cdot b^{m-1}) \bmod q$.
2. **Shift remaining $m - 1$ characters up one power** by multiplying by base $b$.
3. **Add the incoming rightmost character** $T[i + m]$ weighted by $b^0 = 1$:
$$H_{i+1} = \Big(\big(H_i - \text{ord}(T[i]) \cdot b^{m-1}\big) \cdot b + \text{ord}(T[i + m])\Big) \bmod q$$

Each window shift executes in **strictly $O(1)$ arithmetic operations**, completely independent of pattern length $m$!  
To eliminate false-positive modulo collisions (*spurious hits*), whenever `win_hash == pat_hash` we perform an exact slice comparison `text[i : i + m] == pattern` (**Las Vegas** verification guaranteeing $100\%$ exactness).

```python
def polynomial_hash(s: str, base: int = 256, mod: int = 1_000_000_007) -> int:
    """Evaluate Polynomial Rolling Hash via Horner's Rule in O(|s|) time."""
    h = 0
    for ch in s:
        h = (h * base + ord(ch)) % mod
    return h


def rabin_karp_search(
    text: str,
    pattern: str,
    base: int = 256,
    mod: int = 1_000_000_007,
) -> list[int]:
    """Find all occurrences of pattern in text via Rabin-Karp O(1) Rolling Hash."""
    n, m = len(text), len(pattern)
    if m == 0 or m > n:
        return []

    # Precompute highest positional weight: base^(m - 1) % mod in O(log m)
    high_pow = pow(base, m - 1, mod)

    # Compute initial hashes for pattern and first window text[0 .. m-1]
    pat_hash = 0
    win_hash = 0
    for i in range(m):
        pat_hash = (pat_hash * base + ord(pattern[i])) % mod
        win_hash = (win_hash * base + ord(text[i])) % mod

    matches: list[int] = []
    for i in range(n - m + 1):
        # Perform exact character verification only upon hash equality
        if win_hash == pat_hash:
            if text[i : i + m] == pattern:
                matches.append(i)

        # Roll window hash from index i to i + 1 in O(1) time
        if i < n - m:
            leading_removed = (win_hash - ord(text[i]) * high_pow) % mod
            win_hash = (leading_removed * base + ord(text[i + m])) % mod

    return matches
```

- **Time Complexity:**
  - **Expected / Practical:** **$O(n + m)$** because spurious hash collisions occur with negligible probability $\approx 1/q \approx 10^{-9}$.
  - **Worst-Case:** $O(n \cdot m)$ when virtually every position is a genuine match requiring slice verification (e.g., `text = "aaaa..."`, `pattern = "aa..."`).
- **Auxiliary Space:** $S(n, m) = O(1)$ beyond the output match index list.

</details>

---

---

# Part 4: Coding Practice – Easy Level (6 Curated LeetCode & GeeksforGeeks Problems)

## Problem 01. Two Sum

- **Difficulty:** 🟢 Easy
- **Problem ID:** LeetCode 1 | GfG: Two Sum – Pair with Given Sum
- **Practice Links:** [LeetCode #1](https://leetcode.com/problems/two-sum/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/key-pair5616/1)

### Problem Description
Given an array of integers `nums` and an integer `target`, return the indices of the two distinct elements such that they add up to `target`. You may assume that each input has **exactly one valid solution**, and you may not use the same element twice.

**Example:**
```text
Input:  nums = [2, 7, 11, 15], target = 9
Output: [0, 1]  (because nums[0] + nums[1] = 2 + 7 = 9)
```

<details>
<summary><strong>Solution & Python Implementation (One-Pass Hash Map)</strong></summary>

### Algorithm Analysis
- Brute-force nested loops check all $\binom{n}{2}$ pairs in $O(n^2)$ time.
- By maintaining a hash map `seen` mapping `value -> earlier_index`, as we visit `nums[i]` we query `seen` in $O(1)$ expected time for its arithmetic complement `complement = target - nums[i]`.
- If `complement` is already present in `seen`, immediately return `[seen[complement], i]`; otherwise record `seen[nums[i]] = i`. This solves the problem in a **single linear pass**!

```python
def twoSum(nums: list[int], target: int) -> list[int]:
    seen: dict[int, int] = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []
```

- **Time Complexity:** $T(n) = O(n)$ expected time.
- **Auxiliary Space:** $S(n) = O(n)$ to store at most $n$ seen elements.

</details>

---

## Problem 02. Contains Duplicate & Contains Duplicate II

- **Difficulty:** 🟢 Easy
- **Problem ID:** LeetCode 217 & LeetCode 219
- **Practice Links:** [LeetCode #217](https://leetcode.com/problems/contains-duplicate/) \| [LeetCode #219](https://leetcode.com/problems/contains-duplicate-ii/)

### Problem Description
Implement two foundational duplicate-detection filters using hash sets:
1. `containsDuplicate(nums)` *(LeetCode #217)*: Return `True` if any value appears at least twice in `nums`, and `False` if every element is distinct.
2. `containsNearbyDuplicate(nums, k)` *(LeetCode #219)*: Return `True` if there exist two distinct indices `i` and `j` such that `nums[i] == nums[j]` and `|i - j| <= k`.

**Example:**
```text
nums = [1, 2, 3, 1], k = 3       -> containsNearbyDuplicate returns True  (|0 - 3| = 3 <= 3)
nums = [1, 2, 3, 1, 2, 3], k = 2 -> containsNearbyDuplicate returns False (closest gap is 3 > 2)
```

<details>
<summary><strong>Solution & Python Implementation (Bounded Sliding-Window Hash Set)</strong></summary>

### Algorithm Analysis
1. **LeetCode #217:** Insert elements incrementally into a `seen` hash set, returning `True` immediately upon the first membership hit (enabling early termination without converting the entire array when duplicates appear early).
2. **LeetCode #219 ($O(\min(n, k))$ Space Sliding-Window Hash Set):** Instead of storing every historical element in $O(n)$ memory, maintain a bounded `window` hash set holding **at most the $k$ most recent elements** preceding index `i`:
   - If `nums[i] in window`, a duplicate exists within index distance $\le k$ $\implies$ return `True`.
   - Insert `nums[i]` into `window`; whenever `len(window) > k`, evict the outgoing element `nums[i - k]`.

```python
def containsDuplicate(nums: list[int]) -> bool:
    seen: set[int] = set()
    for num in nums:
        if num in seen:
            return True
        seen.add(num)
    return False


def containsNearbyDuplicate(nums: list[int], k: int) -> bool:
    window: set[int] = set()
    for i, num in enumerate(nums):
        if num in window:
            return True
        window.add(num)
        if len(window) > k:
            window.remove(nums[i - k])
    return False
```

- **Time Complexity:** $T(n) = O(n)$ expected time for both functions.
- **Auxiliary Space:** $O(n)$ for `containsDuplicate`, and **$O(\min(n, k))$** for `containsNearbyDuplicate` (ideal for unbounded streaming pipelines with bounded deduplication windows!).

</details>

---

## Problem 03. Valid Anagram

- **Difficulty:** 🟢 Easy
- **Problem ID:** LeetCode 242 | GfG: Anagram
- **Practice Links:** [LeetCode #242](https://leetcode.com/problems/valid-anagram/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/anagram-1587115620/1)

### Problem Description
Given two strings `s` and `t`, return `True` if `t` is an anagram of `s` (formed by rearranging the exact multiset of characters of `s`), and `False` otherwise. Design your solution so it generalizes cleanly to arbitrary Unicode characters.

**Example:**
```text
Input: s = "anagram", t = "nagaram" -> Output: True
Input: s = "rat",     t = "car"     -> Output: False
```

<details>
<summary><strong>Solution & Python Implementation (Frequency Counter Hash Map)</strong></summary>

### Algorithm Analysis
- If `len(s) != len(t)`, immediately return `False` in $O(1)$ time.
- Sorting both strings (`sorted(s) == sorted(t)`) costs $O(n \log n)$ time and $O(n)$ copy space.
- Using a single frequency hash map `freq`, increment counts across `s` and decrement counts across `t`. If any character in `t` is missing from `freq` or already depleted to `0`, immediately return `False`. Because `len(s) == len(t)`, passing the entire loop without hitting zero early guarantees all final counts equal `0`.

```python
def isAnagram(s: str, t: str) -> bool:
    if len(s) != len(t):
        return False

    freq: dict[str, int] = {}
    for ch in s:
        freq[ch] = freq.get(ch, 0) + 1

    for ch in t:
        if ch not in freq or freq[ch] == 0:
            return False
        freq[ch] -= 1

    return True
```

- **Time Complexity:** $T(n) = O(n)$ expected time.
- **Auxiliary Space:** $S(n) = O(\Sigma)$ where $\Sigma$ is the number of distinct characters ($O(1)$ for lowercase English ASCII, $O(n)$ for general Unicode).

</details>

---

## Problem 04. Isomorphic Strings

- **Difficulty:** 🟢 Easy
- **Problem ID:** LeetCode 205 | GfG: Isomorphic Strings
- **Practice Links:** [LeetCode #205](https://leetcode.com/problems/isomorphic-strings/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/isomorphic-strings-1587115620/1)

### Problem Description
Two strings `s` and `t` of equal length are **isomorphic** if characters in `s` can be replaced to produce `t` under a strict **one-to-one bijection**: every occurrence of a character in `s` must map consistently to the same character in `t`, and **no two distinct characters may map to the same character** (a character may map to itself).

**Example:**
```text
s = "egg",   t = "add"   -> True  ('e' <-> 'a', 'g' <-> 'd')
s = "foo",   t = "bar"   -> False ('o' cannot map to both 'a' and 'r')
s = "badc",  t = "baba"  -> False ('b' -> 'b' and 'd' -> 'b' violates injectivity!)
```

<details>
<summary><strong>Solution & Python Implementation (Bidirectional Hash Mapping)</strong></summary>

### Algorithm Analysis
A classic pitfall is maintaining only a forward dictionary `s_to_t`, which fails on `s = "badc", t = "baba"` where two distinct source characters `'b'` and `'d'` collide onto the same target character `'b'`.  
Maintaining **two mutually inverse hash maps** (`s_to_t` and `t_to_s`) enforces full $1 \leftrightarrow 1$ bijectivity in a single linear pass.

```python
def isIsomorphic(s: str, t: str) -> bool:
    if len(s) != len(t):
        return False

    s_to_t: dict[str, str] = {}
    t_to_s: dict[str, str] = {}

    for c1, c2 in zip(s, t):
        if c1 in s_to_t and s_to_t[c1] != c2:
            return False
        if c2 in t_to_s and t_to_s[c2] != c1:
            return False
        s_to_t[c1] = c2
        t_to_s[c2] = c1

    return True
```

- **Time Complexity:** $T(n) = O(n)$ expected time.
- **Auxiliary Space:** $S(n) = O(\Sigma)$ where $\Sigma$ is alphabet size ($\le 256$ for extended ASCII $\implies O(1)$).

</details>

---

## Problem 05. First Unique Character in a String

- **Difficulty:** 🟢 Easy
- **Problem ID:** LeetCode 387 | GfG: Non Repeating Character
- **Practice Links:** [LeetCode #387](https://leetcode.com/problems/first-unique-character-in-a-string/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/non-repeating-character-1587115620/1)

### Problem Description
Given a string `s`, locate the first non-repeating character in it and return its 0-based index. If no such character exists, return `-1`.

**Example:**
```text
Input: s = "leetcode"     -> Output: 0  ('l' at index 0 occurs once)
Input: s = "loveleetcode" -> Output: 2  ('v' at index 2 is the earliest unique character)
Input: s = "aabb"         -> Output: -1
```

<details>
<summary><strong>Solution & Python Implementation (Two-Pass Frequency Hash Map)</strong></summary>

### Algorithm Analysis
- **Pass 1:** Populate a frequency map `freq[ch]` counting total occurrences of each character across `s`.
- **Pass 2:** Scan `s` left-to-right by index `0 .. n-1` and return the first index `i` satisfying `freq[s[i]] == 1`.

```python
def firstUniqChar(s: str) -> int:
    freq: dict[str, int] = {}
    for ch in s:
        freq[ch] = freq.get(ch, 0) + 1

    for i, ch in enumerate(s):
        if freq[ch] == 1:
            return i

    return -1
```

- **Time Complexity:** $T(n) = O(n)$ expected time (two sequential linear passes).
- **Auxiliary Space:** $S(n) = O(\Sigma)$ ($O(1)$ for a fixed 26-letter alphabet).

</details>

---

## Problem 06. Intersection of Two Arrays

- **Difficulty:** 🟢 Easy
- **Problem ID:** LeetCode 349 | GfG: Intersection of Two Arrays
- **Practice Links:** [LeetCode #349](https://leetcode.com/problems/intersection-of-two-arrays/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/intersection-of-two-arrays2404/1)

### Problem Description
Given two integer arrays `nums1` and `nums2`, return an array of their set intersection. Each element in the result must be **unique**, and you may return the result in any order.

**Example:**
```text
Input:  nums1 = [4, 9, 5], nums2 = [9, 4, 9, 8, 4]
Output: [9, 4]  (or [4, 9])
```

<details>
<summary><strong>Solution & Python Implementation (Space-Optimized Hash Set)</strong></summary>

### Algorithm Analysis
- Swap references if necessary so we always construct `set1` over the **smaller input array**, bounding auxiliary memory to $O(\min(n, m))$.
- Iterate through `nums2`: whenever `num in set1`, append `num` to `result` and **immediately remove `num` from `set1`**. Erasing matched keys on the fly prevents duplicate outputs without allocating a second deduplication set!

```python
def intersection(nums1: list[int], nums2: list[int]) -> list[int]:
    # Build the hash set on the smaller array to minimize memory footprint
    if len(nums1) > len(nums2):
        nums1, nums2 = nums2, nums1

    set1 = set(nums1)
    result: list[int] = []

    for num in nums2:
        if num in set1:
            result.append(num)
            set1.remove(num)  # In-place deduplication avoids a second hash set

    return result
```

- **Time Complexity:** $T(n, m) = O(n + m)$ expected time.
- **Auxiliary Space:** $S(n, m) = O(\min(n, m))$.

</details>

---

---

# Part 5: Coding Practice – Medium Level (6 Curated LeetCode & GeeksforGeeks Problems)

## Problem 07. Group Anagrams

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 49 | GfG: Print Anagrams Together
- **Practice Links:** [LeetCode #49](https://leetcode.com/problems/group-anagrams/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/print-anagrams-together/1)

### Problem Description
Given an array of $N$ lowercase English strings `strs`, group all anagrams together into sublists. You may return the grouped lists in any order.

**Example:**
```text
Input:  strs = ["eat", "tea", "tan", "ate", "nat", "bat"]
Output: [["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]
```

<details>
<summary><strong>Solution & Python Implementation (Canonical 26-Tuple Frequency Key in $O(N \cdot K)$)</strong></summary>

### Algorithm Analysis: Designing Canonical Immutable Hash Keys
- **Suboptimal Sorting Approach:** Hashing `"".join(sorted(word))` costs $O(N \cdot K \log K)$ time where $K$ is maximum string length.
- **Optimal $O(N \cdot K)$ Character-Count Vector Key:** Two lowercase strings are anagrams **if and only if** they possess identical 26-letter frequency histograms `'a'..'z'`.
  - Applying Python's Hashability Contract: A mutable `counts = [0] * 26` `list` **cannot** serve as a dictionary key (`TypeError: unhashable type: 'list'`).
  - Converting it into an immutable **`tuple(counts)`** takes $O(26) = O(1)$ time and produces a hashable canonical representation, achieving optimal linear time across total input characters!

```python
from collections import defaultdict


def groupAnagrams(strs: list[str]) -> list[list[str]]:
    groups: dict[tuple[int, ...], list[str]] = defaultdict(list)

    for word in strs:
        counts = [0] * 26
        for ch in word:
            counts[ord(ch) - ord("a")] += 1
        # Freeze mutable list into an immutable 26-tuple hash key
        groups[tuple(counts)].append(word)

    return list(groups.values())
```

- **Time Complexity:** $T(N, K) = O(N \cdot K)$ expected time (eliminating the $\log K$ sorting factor).
- **Auxiliary Space:** $S(N, K) = O(N \cdot K)$ to store all grouped words and canonical tuple keys.

</details>

---

## Problem 08. Subarray Sum Equals K

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 560 | GfG: Subarrays with sum K
- **Practice Links:** [LeetCode #560](https://leetcode.com/problems/subarray-sum-equals-k/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/subarrays-with-sum-k/1)

### Problem Description
Given an integer array `nums` (**which may contain positive numbers, zeros, and negative numbers**) and an integer `k`, return the total number of contiguous non-empty subarrays whose elements sum to `k`.

**Example:**
```text
Input:  nums = [1, -1, 0], k = 0
Output: 3  (matching contiguous subarrays: [1, -1], [0], and [1, -1, 0])
```

<details>
<summary><strong>Solution & Python Implementation (Prefix Sum + Frequency Hash Map)</strong></summary>

### Algorithm Analysis
- **Why Two-Pointer Sliding Window Fails:** Because `nums` can contain **negative integers and zeros**, expanding the window rightwards does not monotonically increase the window sum, invalidating two-pointer contraction!
- **Prefix-Sum Algebraic Identity:**  
  Let $P[i] = \sum_{t=0}^{i} \text{nums}[t]$ denote the cumulative prefix sum through index $i$ (with empty prefix $P[-1] = 0$). Contiguous subarray `nums[j .. i]` ($0 \le j \le i$) sums to $k$ if and only if:
  $$P[i] - P[j - 1] = k \iff P[j - 1] = P[i] - k$$
- Consequently, at index $i$ with running sum `curr_sum` ($= P[i]$), the exact number of valid subarrays ending at $i$ equals **how many times the prefix sum `curr_sum - k` has appeared previously**!
- Seed `prefix_counts = {0: 1}` to account for the empty prefix $P[-1] = 0$, ensuring subarrays starting at index $0$ (where `curr_sum == k`) are counted accurately.

```python
def subarraySum(nums: list[int], k: int) -> int:
    # Seed {0: 1} representing the empty prefix sum before index 0
    prefix_counts: dict[int, int] = {0: 1}
    curr_sum = 0
    total_subarrays = 0

    for num in nums:
        curr_sum += num
        # Add frequency of earlier prefixes matching (curr_sum - k)
        total_subarrays += prefix_counts.get(curr_sum - k, 0)
        # Record current prefix sum frequency
        prefix_counts[curr_sum] = prefix_counts.get(curr_sum, 0) + 1

    return total_subarrays
```

- **Time Complexity:** $T(n) = O(n)$ expected time (single linear scan).
- **Auxiliary Space:** $S(n) = O(n)$ storing up to $n + 1$ distinct prefix sums.

</details>

---

## Problem 09. Longest Consecutive Sequence

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 128 | GfG: Longest Consecutive Subsequence
- **Practice Links:** [LeetCode #128](https://leetcode.com/problems/longest-consecutive-sequence/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/longest-consecutive-subsequence2449/1)

### Problem Description
Given an unsorted integer array `nums`, return the length of the longest consecutive elements sequence (e.g., `[1, 2, 3, 4]`; elements need not be adjacent in the input array). **Mandatory Constraint:** Your algorithm must run in **$O(n)$ expected time** (sorting in $O(n \log n)$ is disallowed).

**Example:**
```text
Input:  nums = [100, 4, 200, 1, 3, 2]
Output: 4  (the longest consecutive sequence is [1, 2, 3, 4] of length 4)
```

<details>
<summary><strong>Solution & Python Implementation (Sequence-Start Guard on Hash Set)</strong></summary>

### Algorithm Analysis & $O(n)$ Amortized Proof
1. Insert all numbers into `num_set = set(nums)` to deduplicate values and enable $O(1)$ membership queries.
2. Naively running `while (curr + 1) in num_set` from *every* element `num` would re-scan `[1, 2, ..., n]` starting from `1`, from `2`, from `3`, etc., degrading to $O(n^2)$!
3. **Key Insight (Sequence-Start Guard):** An integer `num` is the **true starting minimum of a consecutive streak** if and only if **`(num - 1) not in num_set`**!
   - Whenever `(num - 1) in num_set`, we skip `num` in $O(1)$ time because it belongs to a streak that will be counted from its true minimum element.
   - Consequently, the inner `while` loop visits each element in `num_set` **at most once across the entire execution**, bounding total hash lookups across both loops by $\le 2n = O(n)$!

```python
def longestConsecutive(nums: list[int]) -> int:
    num_set = set(nums)
    best = 0

    for num in num_set:
        # Only expand forward if num is the true start of a consecutive streak
        if (num - 1) not in num_set:
            curr = num
            streak = 1
            while (curr + 1) in num_set:
                curr += 1
                streak += 1
            if streak > best:
                best = streak

    return best
```

- **Time Complexity:** $T(n) = O(n)$ expected time.
- **Auxiliary Space:** $S(n) = O(n)$ for `num_set`.

</details>

---

## Problem 10. Longest Substring Without Repeating Characters

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 3 | GfG: Length of the longest substring
- **Practice Links:** [LeetCode #3](https://leetcode.com/problems/longest-substring-without-repeating-characters/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/length-of-the-longest-substring3036/1)

### Problem Description
Given a string `s`, find the length of the longest **contiguous substring** without duplicate characters.

**Example:**
```text
Input: s = "abcabcbb" -> Output: 3 ("abc")
Input: s = "pwwkew"   -> Output: 3 ("wke")
Input: s = "abba"     -> Output: 2 ("ab" or "ba")
```

<details>
<summary><strong>Solution & Python Implementation (Direct-Jump Sliding Window + Last-Seen Map)</strong></summary>

### Algorithm Analysis
- Maintain an active duplicate-free sliding window `[left .. right]` alongside a hash map `last_seen` recording each character's **most recent index**.
- When `right` encounters a character `ch` present in `last_seen`:
  - **Classic `"abba"` Boundary Trap:** At `right = 3` (second `'a'`), `left` has already advanced to `2` (past the duplicate `'b'`), whereas `last_seen['a'] = 0 < left`. That old `'a'` at index `0` lies **outside to the left of the active window**, so `left` must **never move backward** to `0 + 1 = 1`!
  - Exact Invariant: Jump `left = last_seen[ch] + 1` **only when `last_seen[ch] >= left`**. Storing indices lets `left` leap directly past the duplicate in $O(1)$ rather than stepping one character at a time.

```python
def lengthOfLongestSubstring(s: str) -> int:
    last_seen: dict[str, int] = {}
    left = 0
    max_len = 0

    for right, ch in enumerate(s):
        # Advance left boundary only if the previous occurrence lies inside [left .. right]
        if ch in last_seen and last_seen[ch] >= left:
            left = last_seen[ch] + 1

        last_seen[ch] = right
        curr_len = right - left + 1
        if curr_len > max_len:
            max_len = curr_len

    return max_len
```

- **Time Complexity:** $T(n) = O(n)$ expected time (single pass).
- **Auxiliary Space:** $S(n) = O(\min(n, \Sigma))$ where $\Sigma$ is character set size.

</details>

---

## Problem 11. Contiguous Array (Longest Subarray with Equal 0s and 1s)

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 525 | GfG: Largest subarray of 0's and 1's
- **Practice Links:** [LeetCode #525](https://leetcode.com/problems/contiguous-array/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/largest-subarray-of-0s-and-1s/1)

### Problem Description
Given a binary array `nums` containing only `0` and `1`, return the maximum length of a contiguous subarray with an **equal number of `0`s and `1`s**.

**Example:**
```text
Input: nums = [0, 1, 0]                -> Output: 2 (subarray [0, 1] or [1, 0])
Input: nums = [0, 0, 1, 0, 0, 0, 1, 1] -> Output: 6 (subarray [1, 0, 0, 0, 1, 1] spanning indices 2..7 has three 0s and three 1s)
```

<details>
<summary><strong>Solution & Python Implementation (Prefix Balance Hash Map `0 -> -1, 1 -> +1`)</strong></summary>

### Algorithm Analysis
- **Polarity Transformation:** Treat every `1` as `+1` and every `0` as `-1` in a running prefix sum `balance`. A subarray `nums[j + 1 .. i]` contains equal counts of `0`s and `1`s **if and only if its net balance change is zero**, meaning:
  $$\text{balance}[i] = \text{balance}[j]$$
- To **maximize subarray length** $i - j$, our hash map `first_seen` records **only the earliest (smallest) index** at which each `balance` value ever occurred (never overwriting existing entries on subsequent hits!).
- Seeding `first_seen = {0: -1}` represents net balance $0$ prior to index `0`, so balanced prefixes starting at index `0` compute length $i - (-1) = i + 1$ seamlessly.

```python
def findMaxLength(nums: list[int]) -> int:
    # Store ONLY the earliest index where each running balance occurred; seed 0 at -1
    first_seen: dict[int, int] = {0: -1}
    balance = 0
    max_len = 0

    for i, bit in enumerate(nums):
        balance += 1 if bit == 1 else -1
        if balance in first_seen:
            curr_len = i - first_seen[balance]
            if curr_len > max_len:
                max_len = curr_len
        else:
            # Preserve earliest occurrence to maximize span (i - j)
            first_seen[balance] = i

    return max_len
```

- **Time Complexity:** $T(n) = O(n)$ expected time.
- **Auxiliary Space:** $S(n) = O(n)$ (`balance` ranges within $[-n, n]$).

</details>

---

## Problem 12. LRU Cache

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 146 | GfG: LRU Cache
- **Practice Links:** [LeetCode #146](https://leetcode.com/problems/lru-cache/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/lru-cache/1)

### Problem Description
Design a data structure implementing a **Least Recently Used (LRU) Cache** initialized with a positive `capacity`:
1. `get(key) -> int`: Return the value associated with `key` if present in the cache (marking `key` as most recently used), otherwise return `-1`.
2. `put(key, value) -> None`: Update the value of `key` if already present, or insert `(key, value)` into the cache (marking it as most recently used). If the number of keys exceeds `capacity`, **evict the least recently used key**.

**Mandatory Performance Constraint:** Both `get` and `put` must execute in **$O(1)$ average time complexity**.

**Example:**
```text
lru = LRUCache(2)
lru.put(1, 1)   # cache order (MRU -> LRU): [1=1]
lru.put(2, 2)   # cache order: [2=2, 1=1]
lru.get(1)      # returns 1; promotes key 1 -> cache order: [1=1, 2=2]
lru.put(3, 3)   # capacity exceeded -> evicts LRU key 2 -> cache order: [3=3, 1=1]
lru.get(2)      # returns -1 (evicted)
```

<details>
<summary><strong>Solution & Python Implementation (Hybrid Hash Map + Sentinel Doubly Linked List)</strong></summary>

### Architectural Analysis
Why combine a **Hash Map** with a **Doubly Linked List**?
- A standalone **Hash Map** provides $O(1)$ key lookup, but cannot detach an arbitrary interior item and promote it to the front of a recency queue in $O(1)$ without linked node pointers.
- A standalone **Doubly Linked List** supports $O(1)$ node unlinking (`_remove_node`), $O(1)$ promotion right after dummy `head` (*Most Recently Used* position), and $O(1)$ eviction right before dummy `tail` (`tail.prev`, *Least Recently Used* position), but requires $O(n)$ search to find a node by key.
- **Synergistic Fusion:** Map `self.cache: dict[int, _DLinkedNode]` directly from `key` to the `_DLinkedNode` pointer inside the Doubly Linked List!
- **Crucial Invariant:** Every `_DLinkedNode` must store **`node.key`** alongside `node.val`, so when evicting `lru_node = self.tail.prev` from the list we can simultaneously delete `del self.cache[lru_node.key]` from the hash map in $O(1)$ time!

```python
class _DLinkedNode:
    __slots__ = ("key", "val", "prev", "next")

    def __init__(self, key: int = 0, val: int = 0) -> None:
        self.key = key
        self.val = val
        self.prev: _DLinkedNode | None = None
        self.next: _DLinkedNode | None = None


class LRUCache:
    """Production O(1) LRU Cache: Hash Map + Doubly Linked List with Dummy Sentinels."""

    def __init__(self, capacity: int) -> None:
        self.capacity = capacity
        self.cache: dict[int, _DLinkedNode] = {}

        # Permanent dummy sentinels: head (MRU boundary) & tail (LRU boundary)
        self.head = _DLinkedNode()
        self.tail = _DLinkedNode()
        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove_node(self, node: _DLinkedNode) -> None:
        """Detach a known node from the Doubly Linked List in strict O(1) time."""
        prev_node = node.prev
        next_node = node.next
        prev_node.next = next_node
        next_node.prev = prev_node

    def _add_to_front(self, node: _DLinkedNode) -> None:
        """Insert node immediately after dummy head (MRU position) in strict O(1) time."""
        first = self.head.next
        node.prev = self.head
        node.next = first
        self.head.next = node
        first.prev = node

    def _move_to_front(self, node: _DLinkedNode) -> None:
        """Promote an existing node to the MRU front in strict O(1) time."""
        self._remove_node(node)
        self._add_to_front(node)

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        node = self.cache[key]
        self._move_to_front(node)
        return node.val

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            node = self.cache[key]
            node.val = value
            self._move_to_front(node)
            return

        new_node = _DLinkedNode(key, value)
        self.cache[key] = new_node
        self._add_to_front(new_node)

        if len(self.cache) > self.capacity:
            # Evict the Least Recently Used node sitting immediately before dummy tail
            lru_node = self.tail.prev
            self._remove_node(lru_node)
            del self.cache[lru_node.key]
```

- **Time Complexity:** Both `get(key)` and `put(key, value)` execute in **$O(1)$ expected time** (strict $O(1)$ pointer relinking plus 1–2 $O(1)$ dictionary operations).
- **Space Complexity:** $S(\text{capacity}) = O(\text{capacity})$ storing at most `capacity` map entries and `capacity + 2` doubly linked nodes.

</details>

---

> © 2026 Dr. Minh Duc Vu – Faculty of Data Science and Artificial Intelligence, National Economics University (NEU).
