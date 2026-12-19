# Lecture: Hash Functions, Hash Tables & Collision Resolution

**Last updated:** December 19, 2026

> **Course:** Data Structures and Algorithms in Python (DSAI1002)  
> **Lecturer:** Dr. Minh Duc Vu (`minhvd@neu.edu.vn`)  
> **Institution:** Faculty of Data Science and Artificial Intelligence – National Economics University (NEU)

---

## 1. Learning Objectives & The Map / Dictionary ADT

### 1.1. Learning Objectives

Upon completing this lecture, students will be able to:

- Formalize the **Map (Dictionary / Associative Array) Abstract Data Type (ADT)** and contrast elementary implementations (unsorted lists, sorted arrays, self-balancing binary search trees, and direct-address tables).
- Decompose a **hash function** into its two canonical stages — **hash code map** ($h_1: U \to \mathbb{Z}$) and **compression map** ($h_2: \mathbb{Z} \to \{0, \dots, m-1\}$) — and implement **Polynomial Rolling Hash via Horner's Rule** alongside **Division** and **MAD (Multiply-Add-and-Divide)** compression.
- Explain Python's **hashability contract** (`__hash__` and `__eq__`) and prove why mutable containers (`list`, `dict`, `set`) cannot serve as dictionary keys.
- Quantify why collisions are mathematically inevitable using the **Pigeonhole Principle** and the **Birthday Paradox**, and interpret the **load factor** $\alpha = n / m$.
- Design, trace, and implement **Separate Chaining** from scratch in Python, deriving its $O(1 + \alpha)$ expected time complexity under the **Simple Uniform Hashing Assumption (SUHA)**.
- Design, trace, and implement **Open Addressing** schemes (**Linear Probing**, **Quadratic Probing**, and **Double Hashing**), diagnose **primary and secondary clustering**, and implement **Lazy Deletion (`_TOMBSTONE`)** without breaking probe chains.
- Prove **amortized $O(1)$ insertion** under **dynamic rehashing** and explain the internal two-array architecture of CPython's modern **compact `dict`**.
- Architect an $O(1)$ amortized real-time **Duplicate Payment Deduplicator and Rolling-Window Fraud Velocity Aggregator** for financial and e-commerce transaction streams.

---

### 1.2. The Map / Dictionary Abstract Data Type (ADT)

Many real-world computing systems retrieve records not by sequential integer position $0, 1, \dots, n-1$, but by a unique **key** $k$ drawn from a universe of keys $U$:

- Banking ledger: `account_number -> AccountBalance`
- E-commerce catalog: `sku_code -> ProductRecord`
- Domain Name System (DNS): `hostname -> ip_address`
- Compiler symbol table: `identifier_name -> VariableMetadata`

A **Map** (also called a **Dictionary** or **Associative Container**) stores a dynamic collection $M$ of key-value entries $(k, v)$ where keys are **unique**, supporting four core operations:

| Operation | Python `dict` Syntax | Semantics |
| :--- | :--- | :--- |
| `put(k, v)` | `M[k] = v` | Insert pair $(k, v)$ into $M$; if key $k$ already exists, overwrite its associated value with $v$. |
| `get(k)` | `M[k]` / `M.get(k)` | Return the value $v$ associated with key $k$ (or raise `KeyError` / return a default if absent). |
| `remove(k)` | `del M[k]` / `M.pop(k)` | Delete the entry with key $k$ and return its value (or raise `KeyError` if absent). |
| `contains(k)` | `k in M` | Return `True` if key $k$ exists in $M$, and `False` otherwise. |

Auxiliary operations include `len(M)` (number of stored pairs $n$), `is_empty()`, and iteration over `keys()`, `values()`, and `items()`.

---

### 1.3. Why Elementary Data Structures Fall Short

Before introducing hash tables, let us examine how previously studied data structures perform when implementing the Map ADT for $n$ stored entries drawn from a key universe $U$:

1. **Unsorted List / Array of `(k, v)` Pairs:**
   - Searching (`get`, `contains`) and deletion (`remove`) require scanning up to $n$ elements sequentially $\implies \Theta(n)$ worst-case time.
   - Even `put(k, v)` requires an $O(n)$ scan first to verify whether key $k$ already exists so key uniqueness is preserved!

2. **Sorted Array (Ordered by Key $k$):**
   - Binary search accelerates `get(k)` and `contains(k)` to $O(\log n)$ time (requiring keys to support a total order $< $).
   - However, `put(k, v)` and `remove(k)` must shift up to $n$ elements in contiguous memory to preserve sorted order $\implies O(n)$ worst-case time.

3. **Self-Balancing Binary Search Tree (AVL Tree / Red-Black Tree):**
   - Guarantees $O(\log n)$ worst-case time for `get`, `put`, `remove`, and `contains`, while naturally supporting ordered queries (`min`, `max`, predecessor/successor, range queries).
   - Limitations: Requires keys to be mutually comparable ($k_1 < k_2$), incurs pointer overhead per tree node, and chases $\Theta(\log n)$ non-contiguous pointers across RAM (poor CPU cache locality). For workloads that only need exact-key lookup without ordering, can we beat $O(\log n)$ and reach **$O(1)$**?

4. **Direct-Address Table (DAT):**
   - Suppose every key is already a small integer from a bounded universe $U = \{0, 1, \dots, |U|-1\}$. We allocate an array `T[0 .. |U|-1]` of size $|U|$ and store entry $(k, v)$ directly at slot `T[k]`.
   - `get(k)`, `put(k, v)`, `remove(k)`, and `contains(k)` execute in **strict worst-case $O(1)$ time** via a single array index!
   - **Fatal Flaws of Direct Addressing:**
     - **Astronomical Memory Waste $\Theta(|U|)$:** If keys are 12-digit national citizen IDs ($|U| = 10^{12}$) or 64-bit transaction IDs ($|U| = 2^{64} \approx 1.84 \times 10^{19}$), allocating an array of size $|U|$ requires terabytes or exabytes of RAM even when storing only $n = 10{,}000$ active records!
     - **Non-Integer Keys:** Arbitrary strings (`"CUST-2026-VN"`), tuples, or composite domain objects cannot directly index a flat memory array.

| Underlying Implementation | `get(k)` | `put(k, v)` | `remove(k)` | Space Complexity | Key Requirement |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Unsorted Array / Linked List | $O(n)$ | $O(n)$* | $O(n)$ | $\Theta(n)$ | Equality (`==`) |
| Sorted Array (Binary Search) | $O(\log n)$ | $O(n)$ | $O(n)$ | $\Theta(n)$ | Total Order (`<`) |
| Balanced BST (AVL / Red-Black) | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ | $\Theta(n)$ | Total Order (`<`) |
| Direct-Address Table | $O(1)$ | $O(1)$ | $O(1)$ | $\Theta(\|U\|)$ | Integer in $[0, \|U\|-1]$ |
| **Hash Table (Expected)** | **$O(1)$** | **$O(1)$**† | **$O(1)$**† | **$\Theta(n + m)$** | **Hashable (`hash`, `==`)** |

*\*Checking for duplicate keys before appending takes $O(n)$. †Expected & amortized with dynamic resizing ($m = \Theta(n)$).*

> **Core Motivation of Hashing:** A **Hash Table** combines the $O(1)$ speed of direct addressing with the $\Theta(n)$ compact memory footprint of dynamic arrays by introducing a mathematical mapping $h: U \to \{0, 1, \dots, m-1\}$ that projects arbitrary keys from a vast universe $U$ into a compact bucket array of size $m = \Theta(n)$.

---

## 2. Hash Functions: The Two-Stage Pipeline

### 2.1. Architecture: Hash Code Map + Compression Map

Designing a single monolithic function from every conceivable key type (strings, tuples, floats, dates, custom classes) directly onto $\{0, 1, \dots, m-1\}$ would tightly couple key representation to the current table capacity $m$. Instead, industrial hash tables decouple $h(k) = h_2(h_1(k))$ into a clean **two-stage pipeline**:

```text
  Arbitrary Key k in U        Hash Code z in Z           Bucket Index i in [0, m-1]
+----------------------+   h1: Hash Code   +-----------+   h2: Compression   +---------+
|  "TX-2026-NEU-9981"  | ----------------> | 841902371 | ------------------> |   i=4   |
|  ("VCB", 100245)     |   (Type-specific, |  -9283741 |   (Table-specific,  |   i=11  |
|  3.141592653589793   |    independent    | 329481723 |    depends on m)    |   i=0   |
+----------------------+       of m)       +-----------+                     +---------+
```

1. **Stage 1 — Hash Code Map ($h_1: U \to \mathbb{Z}$):** Converts an arbitrary key $k$ of any hashable data type into an integer $z$ (positive or negative), completely independent of the bucket array capacity $m$. In Python, this role is fulfilled by the built-in `hash(k)` / `k.__hash__()`.
2. **Stage 2 — Compression Map ($h_2: \mathbb{Z} \to \{0, 1, \dots, m-1\}$):** Compresses the arbitrary integer $z$ into a valid array index inside the current bucket array `table[0 .. m-1]`.

---

### 2.2. Stage 1: Hash Code Techniques ($h_1$)

#### (a) Integer Cast & Bit Reinterpretation
For primitive types whose bit representation already fits within a machine word (booleans, small integers, ASCII/Unicode code points via `ord(c)`, 64-bit IEEE-754 floats reinterpreted as bit patterns), we can directly use the integer value itself (e.g., $h_1(x) = x$).

#### (b) Component Sum — and Why Anagram Collisions Occur
For multi-part objects or strings $s = c_0 c_1 \dots c_{L-1}$ of length $L$, a naive idea is to sum the integer codes of their components:

$$h_1(s) = \sum_{i=0}^{L-1} \operatorname{ord}(c_i)$$

While deterministic and $O(L)$, component summation suffers from **two severe defects**:
1. **Order Invariance (Anagram Collisions):** Addition is commutative ($a + b = b + a$), so every permutation of the same characters maps to the **exact same integer**! For instance, `"stop"`, `"tops"`, `"pots"`, and `"spot"` all yield $115 + 116 + 111 + 112 = 454$. Similarly, banking transaction pairs `("USER_A", "USER_B")` and `("USER_B", "USER_A")` collide identically if component hashes are merely summed.
2. **Narrow Clustering Range:** An 8-character uppercase ASCII string (`'A'=65` to `'Z'=90`) can only produce sums in $[520, 720]$ — spanning merely $201$ possible values regardless of whether the hash table has $m = 100{,}000$ buckets!

#### (c) Polynomial Rolling Hash & Horner's Rule
To make character **position** matter, we treat string $s = c_0 c_1 \dots c_{L-1}$ as the coefficients of a polynomial evaluated at a fixed non-zero integer base $a \notin \{0, 1\}$ (classic empirical choices: prime bases $a \in \{31, 33, 37, 41, 257\}$):

$$h_1(s) = c_0 a^{L-1} + c_1 a^{L-2} + \dots + c_{L-2} a + c_{L-1} = \sum_{i=0}^{L-1} c_i \, a^{L-1-i}$$

Computing each power $a^{L-1-i}$ naively could take $O(L^2)$ multiplications, and in Python arbitrary-precision integers can grow to thousands of digits for long strings. Instead, we factor the polynomial nestedly using **Horner's Rule** modulo a large Mersenne prime $M = 2^{61} - 1$:

$$h_1(s) = \Big(\cdots\big((c_0 \cdot a + c_1) \cdot a + c_2\big)\cdots\Big) \cdot a + c_{L-1} \pmod{M}$$

Horner's Rule evaluates the entire hash in **exact $\Theta(L)$ time** using just **one multiplication and one addition per character**, while supporting $O(1)$ sliding-window updates (the backbone of the **Rabin–Karp** substring search algorithm!).

```python
def component_sum_hash(s: str) -> int:
    """Naive component sum: fast O(L) but blind to character ordering."""
    return sum(ord(ch) for ch in s)


def polynomial_rolling_hash(s: str, base: int = 31, mod: int = (1 << 61) - 1) -> int:
    """
    Evaluate sum_{i=0}^{L-1} ord(s[i]) * base^(L-1-i) mod M in O(L) time
    using Horner's Rule. Eliminates anagram collisions.
    """
    h = 0
    for ch in s:
        h = (h * base + ord(ch)) % mod
    return h


anagrams = ["stop", "tops", "pots", "spot"]
for word in anagrams:
    print(f"{word!r:6s} -> sum={component_sum_hash(word)}, poly={polynomial_rolling_hash(word)}")
# Output:
# 'stop' -> sum=454, poly=3540994
# 'tops' -> sum=454, poly=3566014
# 'pots' -> sum=454, poly=3446974
# 'spot' -> sum=454, poly=3537154
```

---

### 2.3. Stage 2: Compression Functions ($h_2$)

Once $z = h_1(k) \in \mathbb{Z}$ is produced, the compression map folds $z$ onto $\{0, 1, \dots, m-1\}$.

#### (a) The Division Method
$$h_2(z) = z \bmod m$$

*(Note: In Python, `z % m` always yields an integer in `[0, m - 1]` whenever `m > 0`, even for negative `z`, e.g., `-10 % 7 == 4`. In C/C++/Java, `%` can return a negative remainder and requires `((z % m) + m) % m`.)*

Why does the choice of $m$ critically dictate collision rates?
- **Trap 1 — Power of Two ($m = 2^p$):** Computing $z \bmod 2^p$ simply masks the **lowest $p$ bits** of $z$ (`z & (2**p - 1)`) and completely discards the remaining $64 - p$ higher-order bits! Any two keys sharing the same low $p$ bits collide with certainty.
- **Trap 2 — Common Factor Clustering ($\gcd(\text{stride}, m) = d > 1$):** Real-world keys frequently exhibit arithmetic patterns. Suppose memory addresses or auto-incremented batch IDs are multiples of $r = 10$ ($z = 10k$) and we choose $m = 100$. Because $\gcd(10, 100) = 10$, every key hashes only to buckets $\{0, 10, 20, \dots, 90\}$ — leaving **$90\%$ of the hash table permanently empty** while multiplying collisions $10\times$ in the remaining buckets!
- **Best Practice for Division Method:** Choose $m$ to be a **prime number not close to an exact power of 2 or 10** (e.g., $m = 101, 1009, 10007$). Since $\gcd(r, m) = 1$ for every stride $r$ not divisible by prime $m$, arithmetic progressions spread across **all $m$ buckets**.

#### (b) The MAD Method (Multiply-Add-and-Divide)
Even with a prime $m$, structured inputs like $z \in \{m, 2m, 3m, \dots\}$ still collide at bucket $0$ under pure division. The **Multiply-Add-and-Divide (MAD)** method scrambles arithmetic regularities before taking modulo $m$:

$$h_2(z) = \big[(a \cdot z + b) \bmod p\big] \bmod m$$

where:
- $p$ is a prime strictly larger than $m$ (often a large prime such as $10^9 + 7$ or $2^{61} - 1$),
- $a \in \{1, 2, \dots, p-1\}$ is a random non-zero scale factor, and
- $b \in \{0, 1, \dots, p-1\}$ is a random shift offset chosen once when the hash table is created.

By selecting $(a, b)$ uniformly at random at table initialization, MAD forms a **2-Universal Hash Family**: for any two distinct hash codes $z_1 \neq z_2 \pmod p$, the collision probability over the random choice of $(a, b)$ satisfies:

$$\Pr_{a, b}\big[h_2(z_1) = h_2(z_2)\big] \le \frac{1}{m}$$

This guarantees expected $O(1)$ performance **even against adversarial input datasets**!

---

### 2.4. Properties of a Good Hash Function & Python's Hashability Contract

A well-engineered hash function $h(k)$ must satisfy three engineering properties:
1. **Deterministic:** Equal keys must always produce the exact same bucket index within a given table instance ($k_1 = k_2 \implies h(k_1) = h(k_2)$).
2. **Uniform Distribution (Avalanche Behavior):** Small perturbations in the input key (e.g., `"ACC-1001"` vs `"ACC-1002"`) should scatter outputs evenly and independently across $\{0, \dots, m-1\}$.
3. **Fast Computation:** Evaluating $h(k)$ must take $O(1)$ time for fixed-size keys (or $O(L)$ in key byte-length $L$), never dominating the table lookup itself.

#### Python's `__hash__` and `__eq__` Invariant
In Python, any object used as a `dict` key or `set` member must obey the **Hashability Contract**:

> **Fundamental Invariant:** If `x == y` evaluates to `True`, then `hash(x) == hash(y)` **MUST** also evaluate to `True`.
>
> *(Note the contrapositive: `hash(x) != hash(y)` guarantees `x != y`, allowing fast rejection. Conversely, `hash(x) == hash(y)` does **not** imply `x == y` — that is simply a hash collision, resolved by running `==`!)*

For example, in Python `1 == 1.0 == True`, so Python enforces `hash(1) == hash(1.0) == hash(True) == 1`. Consequently, `{1: "a", 1.0: "b", True: "c"}` produces a dictionary of length `1`: `{1: "c"}`!

#### Why Mutable Objects (`list`, `dict`, `set`) Are Unhashable
If you attempt `{[1, 2]: "value"}` in Python, the interpreter immediately raises `TypeError: unhashable type: 'list'` (because `list.__hash__` is explicitly set to `None`). Why?

Suppose Python permitted a mutable list `k = [10, 20]` as a key in a table of size $m = 11$, and initially $h([10, 20]) = 3$. The entry is stored inside bucket `3`. Now suppose the caller mutates `k.append(30)` in place, changing its content hash to $h([10, 20, 30]) = 8$:
1. Searching for `M[k]` computes bucket `8`, fails to find `k`, and falsely raises `KeyError` even though `k` is inside `M`!
2. Searching bucket `3` for `[10, 20]` also fails because the stored object now equals `[10, 20, 30]`. The hash table's structural invariant is irreparably corrupted!

Therefore, **only logically immutable objects** (`int`, `float`, `str`, `bytes`, `frozenset`, `tuple` containing exclusively hashable elements, or custom value objects whose equality-defining attributes never mutate) should implement `__hash__`.

> **Security Note (`PYTHONHASHSEED`):** Since Python 3.3 (PEP 456), CPython hashes `str` and `bytes` using **SipHash-2-4** seeded with a per-process cryptographic random secret. Without randomization, an attacker sending thousands of crafted HTTP query parameters engineered to collide in the same bucket could degrade a web server's `dict` insertions from $O(n)$ total time to $O(n^2)$ (**Hash-Flooding Denial-of-Service Attack**). Because of random seeding, `hash("NEU")` stays deterministic *within* one Python process, but deliberately changes *across* separate Python runs!

```python
class TransactionKey:
    """Custom immutable composite key obeying Python's __eq__ and __hash__ contract."""

    def __init__(self, bank_code: str, tx_id: int) -> None:
        # Store normalized state in read-only private attributes
        self._bank_code: str = bank_code.strip().upper()
        self._tx_id: int = int(tx_id)

    @property
    def bank_code(self) -> str:
        return self._bank_code

    @property
    def tx_id(self) -> int:
        return self._tx_id

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, TransactionKey):
            return NotImplemented
        return (self._bank_code, self._tx_id) == (other._bank_code, other._tx_id)

    def __hash__(self) -> int:
        # Delegate to tuple hashing over the exact same fields used in __eq__!
        return hash((self._bank_code, self._tx_id))

    def __repr__(self) -> str:
        return f"TransactionKey({self._bank_code!r}, {self._tx_id})"


k1 = TransactionKey("vcb", 100245)
k2 = TransactionKey("VCB", 100245)
settlement_map = {k1: "SETTLED"}
assert k1 == k2 and hash(k1) == hash(k2)
assert settlement_map[k2] == "SETTLED"
```

---

## 3. Collisions & Load Factor ($\alpha = n / m$)

### 3.1. Collisions, Pigeonhole Principle, and the Birthday Paradox

A **collision** occurs whenever two distinct keys $k_1 \neq k_2$ map to the exact same bucket index:

$$k_1 \neq k_2 \quad \text{and} \quad h(k_1) = h(k_2)$$

Can we simply invent a "perfect" hash function that never collides? Outside static compile-time keyword sets (*Static Perfect Hashing*), the answer for dynamic datasets is **mathematically no**, for two fundamental reasons:

1. **The Pigeonhole Principle:** Because the key universe $|U|$ (e.g., all possible UTF-8 strings or 64-bit IDs) vastly exceeds the table capacity $m$ ($|U| \gg m$), at least $\lceil |U| / m \rceil$ distinct keys in $U$ are guaranteed to map to the exact same bucket. Furthermore, once $n > m$ keys are inserted, at least one bucket *must* receive two or more keys.
2. **The Birthday Paradox Intuition (Collisions Happen Far Earlier Than $n = m$!):** Even when a hash table is mostly empty ($n \ll m$) and the hash function distributes keys completely uniformly at random, the probability of experiencing *at least one collision* rises quadratically with $n$:

$$P(\text{at least 1 collision}) = 1 - \prod_{i=0}^{n-1} \left(1 - \frac{i}{m}\right) \approx 1 - \exp\!\left(-\frac{n(n-1)}{2m}\right)$$

Consider $m = 365$ buckets (analogous to days of the year):
- At just **$n = 23$ keys** (table only **$6.3\%$ full**!), the probability of a collision already exceeds **$50.7\%$**!
- At **$n = 50$ keys** ($13.7\%$ full), the collision probability reaches **$97.0\%$**!
- In general, collisions exceed $50\%$ probability as soon as $n \approx 1.18\sqrt{m}$. Even in a massive table with $m = 1{,}000{,}000$ buckets, the very first collision typically occurs around **$n \approx 1{,}177$ insertions** (less than $0.12\%$ occupancy!).

> **Architectural Takeaway:** Good hash functions *minimize* collisions, they never *eliminate* them. Every general-purpose hash table relies on a rigorous **Collision Resolution Strategy**.

---

### 3.2. Load Factor ($\alpha$)

We define the **load factor** $\alpha$ of a hash table storing $n$ elements across $m$ buckets as:

$$\alpha = \frac{n}{m}$$

- $\alpha$ measures the **average number of stored keys per bucket**.
- Depending on the collision resolution family:
  - In **Separate Chaining**, buckets hold external chains, so $\alpha$ can theoretically exceed $1$ ($\alpha \ge 0$), though we maintain $\alpha \le 0.75$ via dynamic resizing.
  - In **Open Addressing**, every element resides directly inside one of the $m$ array slots, strictly enforcing $n \le m$ and **$0 \le \alpha \le 1$** (in practice kept below $0.50\text{--}0.66$).

---

## 4. Collision Resolution Strategy 1 — Separate Chaining

### 4.1. Architecture & Memory Layout

In **Separate Chaining**, each slot `buckets[i]` ($0 \le i < m$) of the primary array does not store a single key-value pair directly; instead, it references an auxiliary secondary container (classically a **singly/doubly linked list**, or in Python a compact dynamic `list` bucket) storing all entries $(k, v)$ that hash to index $i$.

Suppose $m = 7$ and $h(k) = k \bmod 7$, and we insert keys `14, 24, 17, 9, 31, 16`:
- $14 \bmod 7 = 0$
- $24 \bmod 7 = 3$, $17 \bmod 7 = 3$, $31 \bmod 7 = 3$ (three-way collision at bucket `3`!)
- $9 \bmod 7 = 2$, $16 \bmod 7 = 2$ (two-way collision at bucket `2`!)

```text
Bucket Array (m = 7)      Auxiliary Collision Chains (n = 6, alpha = 6/7 ≈ 0.857)
+---+
| 0 | ------------------> [ (14, "V1") ] -> None
+---+
| 1 | ------------------> None   (Empty bucket)
+---+
| 2 | ------------------> [ ( 9, "V4") ] -> [ (16, "V6") ] -> None
+---+
| 3 | ------------------> [ (24, "V2") ] -> [ (17, "V3") ] -> [ (31, "V5") ] -> None
+---+
| 4 | ------------------> None
+---+
| 5 | ------------------> None
+---+
| 6 | ------------------> None
+---+
```

Core mechanics on bucket $i = h(k)$:
- **`get(k)` / `contains(k)`:** Compute $i = h(k)$, linearly traverse `buckets[i]` comparing `entry.key == k`. Return `entry.value` if matched; otherwise report absent.
- **`put(k, v)`:** Compute $i = h(k)$, scan `buckets[i]`. If key $k$ already exists in the chain, overwrite its value in place; otherwise append $(k, v)$ to `buckets[i]` and increment $n$.
- **`remove(k)`:** Compute $i = h(k)$, scan `buckets[i]` to unlink/pop the matching entry and decrement $n$ (no tombstones required!).

---

### 4.2. Complexity Analysis under SUHA

To analyze expected performance mathematically, we invoke the **Simple Uniform Hashing Assumption (SUHA)**: any given key $k$ is equally likely and independently mapped to any of the $m$ slots, i.e., $\Pr[h(k) = j] = \frac{1}{m}$ for all $j \in \{0, \dots, m-1\}$.

Let $N_j$ denote the random variable representing the length of chain `buckets[j]`. Since each of the $n$ stored keys lands in bucket $j$ with probability $1/m$, linearity of expectation yields:

$$\mathbb{E}[N_j] = \sum_{r=1}^{n} \frac{1}{m} = \frac{n}{m} = \alpha$$

Assuming $h(k)$ executes in $O(1)$ time:
1. **Unsuccessful Search (`k not in M`):** Hashes $k$ to bucket $j$ in $\Theta(1)$ time and traverses all $N_j$ elements in the chain before concluding absence. Expected comparisons $= \mathbb{E}[N_j] = \alpha \implies \mathbf{\Theta(1 + \alpha)}$ expected time.
2. **Successful Search (`k in M`):** Searches for one of the $n$ stored keys (equally likely). The number of elements examined *after* (or before) the $r$-th inserted key in its chain has expectation $\frac{n - 1}{2m} = \frac{\alpha}{2} - \frac{1}{2m}$. Including $O(1)$ hashing and comparing $k$ itself gives $1 + \frac{\alpha}{2} - \frac{1}{2m} \implies \mathbf{\Theta(1 + \alpha)}$ expected time.
3. **Worst-Case Time:** If an adversary crafts $n$ colliding keys (or a defective hash function maps every key to a single bucket), one chain degenerates into a list of length $n$, degrading `get`, `put`, and `remove` to **$\Theta(n)$** worst-case time. *(Modern libraries such as Java 8+ `HashMap` mitigate this by converting chains of length $\ge 8$ into Red-Black Trees, capping worst-case lookup at $O(\log n)$ when keys are comparable.)*

> **Crucial Corollary:** Whenever we maintain $m = \Theta(n)$ via dynamic resizing so that $\alpha \le \alpha_{\max} = O(1)$ (e.g., $\alpha_{\max} = 0.75$), $\Theta(1 + \alpha) = \Theta(1)$: **Separate Chaining achieves $O(1)$ expected time for search, insertion, and deletion!**

---

### 4.3. Complete Python Implementation: `ChainingHashTable`

```python
import random
from typing import Any, Iterator, List, Tuple


def _is_prime(num: int) -> bool:
    if num < 2:
        return False
    if num in (2, 3):
        return True
    if num % 2 == 0 or num % 3 == 0:
        return False
    d = 5
    while d * d <= num:
        if num % d == 0 or num % (d + 2) == 0:
            return False
        d += 6
    return True


def _next_prime(at_least: int) -> int:
    candidate = max(2, at_least)
    if candidate > 2 and candidate % 2 == 0:
        candidate += 1
    while not _is_prime(candidate):
        candidate += 2 if candidate > 2 else 1
    return candidate


class ChainingHashTable:
    """Separate Chaining Hash Table using MAD compression and dynamic prime resizing."""

    def __init__(
        self,
        initial_capacity: int = 11,
        max_load_factor: float = 0.75,
        seed: int = 42,
    ) -> None:
        self._m: int = _next_prime(initial_capacity)
        self._n: int = 0
        self._max_load: float = max_load_factor
        self._buckets: List[List[Tuple[Any, Any]]] = [[] for _ in range(self._m)]

        # MAD parameters: h2(z) = ((a * z + b) mod p) mod m
        self._p: int = 1_000_000_007
        rng = random.Random(seed)
        self._a: int = rng.randint(1, self._p - 1)
        self._b: int = rng.randint(0, self._p - 1)

    def _bucket_index(self, key: Any) -> int:
        z = hash(key)
        return ((self._a * z + self._b) % self._p) % self._m

    @property
    def load_factor(self) -> float:
        return self._n / self._m

    def __len__(self) -> int:
        return self._n

    def contains(self, key: Any) -> bool:
        idx = self._bucket_index(key)
        return any(k == key for k, _ in self._buckets[idx])

    __contains__ = contains

    def get(self, key: Any, default: Any = None) -> Any:
        idx = self._bucket_index(key)
        for k, v in self._buckets[idx]:
            if k == key:
                return v
        return default

    def __getitem__(self, key: Any) -> Any:
        idx = self._bucket_index(key)
        for k, v in self._buckets[idx]:
            if k == key:
                return v
        raise KeyError(key)

    def put(self, key: Any, value: Any) -> None:
        idx = self._bucket_index(key)
        chain = self._buckets[idx]
        for i, (k, _) in enumerate(chain):
            if k == key:
                chain[i] = (key, value)  # Update existing key in place
                return
        chain.append((key, value))
        self._n += 1
        if self.load_factor > self._max_load:
            self._resize(_next_prime(2 * self._m))

    __setitem__ = put

    def remove(self, key: Any) -> Any:
        idx = self._bucket_index(key)
        chain = self._buckets[idx]
        for i, (k, v) in enumerate(chain):
            if k == key:
                chain.pop(i)
                self._n -= 1
                return v
        raise KeyError(key)

    __delitem__ = remove

    def _resize(self, new_capacity: int) -> None:
        old_items = [(k, v) for chain in self._buckets for k, v in chain]
        self._m = new_capacity
        self._buckets = [[] for _ in range(self._m)]
        self._n = 0
        for k, v in old_items:
            self.put(k, v)

    def items(self) -> Iterator[Tuple[Any, Any]]:
        for chain in self._buckets:
            for pair in chain:
                yield pair


# Quick verification
cht = ChainingHashTable(initial_capacity=7)
for idx in range(25):
    cht.put(f"SKU-{idx:03d}", idx * 1000)
assert len(cht) == 25 and cht["SKU-010"] == 10000
cht["SKU-010"] = 99999
assert cht.get("SKU-010") == 99999
assert cht.remove("SKU-000") == 0 and "SKU-000" not in cht
```

---

## 5. Collision Resolution Strategy 2 — Open Addressing

### 5.1. Core Paradigm & Probe Sequences

Separate Chaining allocates secondary list/node structures outside the bucket array, incurring extra pointer memory and scattered heap allocations that cause CPU cache misses. **Open Addressing** eliminates external chains altogether: **every key-value entry resides directly inside the flat bucket array `slots[0 .. m-1]`** (implying $n \le m$, so $\alpha \le 1$).

When inserting a key $k$ whose home slot $h(k, 0)$ is already occupied, Open Addressing deterministically examines a **probe sequence** of alternative array positions:

$$\big\langle h(k, 0),\; h(k, 1),\; h(k, 2),\; \dots,\; h(k, m-1) \big\rangle$$

where $i \in \{0, 1, \dots, m-1\}$ is the **probe number**, continuing until an available slot is located (for insertion) or until the target key $k$ or an empty `None` slot is encountered (for search). Ideally, for every key $k$, the probe sequence forms a permutation of $\{0, 1, \dots, m-1\}$ so every slot can eventually be examined before the table fills up.

---

### 5.2. Linear Probing, Primary Clustering & Lazy Deletion (`_TOMBSTONE`)

#### (a) Formula & Primary Clustering
Given an auxiliary hash function $h'(k) \in \{0, \dots, m-1\}$, **Linear Probing** inspects consecutive slots sequentially (wrapping modulo $m$):

$$h(k, i) = \big(h'(k) + i\big) \bmod m, \qquad i = 0, 1, \dots, m-1$$

- **Advantage:** Exceptional **CPU L1/L2 cache locality** — consecutive probes `h'(k), h'(k)+1, h'(k)+2` sit adjacent inside the exact same 64-byte hardware cache line!
- **Drawback — Primary Clustering:** Occupied slots coalesce into long contiguous blocks (*clusters*). If a contiguous cluster already spans $c$ slots, **any** new key hashing anywhere inside those $c$ slots (or immediately after it) is forced to slide all the way to the cluster's tail, expanding the cluster to length $c + 1$ with probability $\frac{c + 1}{m}$! Moreover, bridging a single empty gap between two clusters of lengths $c_1$ and $c_2$ instantly fuses them into a mega-cluster of length $c_1 + c_2 + 1$. Under Knuth's classic analysis, the expected number of probes degrades sharply as $\alpha \to 1$:

$$\mathbb{E}[\text{probes}_{\text{successful}}] \approx \frac{1}{2}\!\left(1 + \frac{1}{1 - \alpha}\right), \qquad \mathbb{E}[\text{probes}_{\text{unsuccessful}}] \approx \frac{1}{2}\!\left(1 + \frac{1}{(1 - \alpha)^2}\right)$$

At $\alpha = 0.5$, an unsuccessful search averages $2.5$ probes; at $\alpha = 0.9$, it skyrockets to **$50.5$ probes**!

#### (b) Why Naive Deletion (`None`) Breaks Search Chains — The `_TOMBSTONE` Mechanism
Deletion in Open Addressing contains a **classic algorithmic trap**: you **cannot** simply overwrite a deleted slot with `None`!

Let us trace why on a table of size $m = 7$ using Linear Probing $h(k, i) = ((k \bmod 7) + i) \bmod 7$:
1. `put(10, "A")`: $10 \bmod 7 = 3 \implies$ placed at `slots[3]`.
2. `put(17, "B")`: $17 \bmod 7 = 3$ (occupied by `10`) $\to i=1 \implies$ placed at `slots[4]`.
3. `put(24, "C")`: $24 \bmod 7 = 3$ (occupied) $\to 4$ (occupied) $\to i=2 \implies$ placed at `slots[5]`.
4. Now execute **`remove(17)`** at `slots[4]`, followed by **`get(24)`**:

```text
Step 3: After inserting 10, 17, 24 (all share h'(k) = 3):
Index:     0      1      2        3          4          5        6
        +------+------+------+----------+----------+----------+------+
Slots:  | None | None | None | (10,"A") | (17,"B") | (24,"C") | None |
        +------+------+------+----------+----------+----------+------+

BROKEN NAIVE DELETION: Setting slots[4] = None when removing 17
Index:     0      1      2        3          4          5        6
        +------+------+------+----------+----------+----------+------+
Slots:  | None | None | None | (10,"A") |   None   | (24,"C") | None |
        +------+------+------+----------+----------+----------+------+
Now trace get(24):
  i=0 -> idx=3: sees (10,"A") != 24 -> continue probing
  i=1 -> idx=4: sees None! Search stops early and FALSELY returns KeyError(24)!

CORRECT LAZY DELETION: Marking slots[4] = _TOMBSTONE (also called _AVAIL / DUMMY)
Index:     0      1      2        3           4           5        6
        +------+------+------+----------+------------+----------+------+
Slots:  | None | None | None | (10,"A") | _TOMBSTONE | (24,"C") | None |
        +------+------+------+----------+------------+----------+------+
Now trace get(24):
  i=0 -> idx=3: sees (10,"A") != 24 -> continue probing
  i=1 -> idx=4: sees _TOMBSTONE     -> bridge intact! Keep probing!
  i=2 -> idx=5: sees (24,"C") == 24 -> FOUND "C"!
```

**Exact Operational Rules for `_TOMBSTONE` (Lazy Deletion):**
- **`remove(k)`:** Locate slot `idx` containing key `k`, replace `slots[idx]` with the unique sentinel object `_TOMBSTONE`, and decrement active count `n`.
- **`get(k)` / `contains(k)`:** Treat `_TOMBSTONE` as **"formerly occupied — keep probing"**; stop only upon matching `k` or hitting a genuinely virgin `None` slot.
- **`put(k, v)` (Subtle Duplicate-Prevention Rule!):** When probing for `k`, if you encounter a `_TOMBSTONE` at index `t`, **do NOT immediately insert there and stop**! Key `k` might already reside further down the probe chain (like `24` at `slots[5]` above). Instead:
  1. Record `first_tombstone = t` (the earliest tombstone encountered) and **continue probing**.
  2. If key `k` is found later at `idx`, update `slots[idx] = (k, v)` in place (preventing duplicate keys!).
  3. Only once you hit a truly empty `None` slot (proving `k` is absent from the table), insert `(k, v)` into `first_tombstone` (reclaiming the dead slot!) if one was recorded, or into the `None` slot otherwise.

---

### 5.3. Quadratic Probing & Secondary Clustering

To break apart contiguous primary clusters, **Quadratic Probing** spaces probes out quadratically:

$$h(k, i) = \big(h'(k) + c_1 i + c_2 i^2\big) \bmod m \qquad (c_2 \neq 0)$$

In the simplest canonical choice $c_1 = 0, c_2 = 1$:

$$h(k, i) = \big(h'(k) + i^2\big) \bmod m \implies h'(k),\; h'(k)+1,\; h'(k)+4,\; h'(k)+9,\; \dots \pmod m$$

- **Eliminates Primary Clustering:** Keys hashing to neighboring home positions $h'(k_1) = 3$ and $h'(k_2) = 4$ no longer merge into one linear traffic jam; their trajectories diverge immediately ($3, 4, 7, 12\dots$ vs $4, 5, 8, 13\dots$).
- **Secondary Clustering Remains:** Any two keys that collide at the *exact same initial home slot* ($h'(k_1) = h'(k_2)$) still trace the **exact same quadratic sequence** of offsets, creating milder *secondary clustering* (only $m$ distinct probe sequences exist out of $m!$ permutations).
- **The Prime $m$ and $\alpha < 0.5$ Existence Guarantee:** Unlike Linear Probing, Quadratic Probing does *not* visit all $m$ slots (squares modulo $m$ hit roughly half of the residues!). Could `put(k, v)` fail to find an empty slot even when empty slots still exist?
  - **Theorem:** *If table size $m$ is a **prime number** and the table is **strictly less than half full** ($\alpha = n/m < 0.5$, counting tombstones), then Quadratic Probing $h(k, i) = (h'(k) + i^2) \bmod m$ is **guaranteed** to visit $\lceil m/2 \rceil$ distinct slots during $0 \le i \le \lfloor m/2 \rfloor$ and therefore **always** locates an empty slot!*
  - **Proof Sketch (by Contradiction):** Suppose two distinct probe steps $0 \le i < j \le \lfloor m/2 \rfloor$ landed on the same slot: $h'(k) + i^2 \equiv h'(k) + j^2 \pmod m \implies (j - i)(j + i) \equiv 0 \pmod m$. Since $m$ is prime, $m$ must divide $(j - i)$ or $(j + i)$. Yet $0 < j - i \le \lfloor m/2 \rfloor < m$ and $0 < j + i < 2 \lfloor m/2 \rfloor < m$ — neither factor can be a multiple of $m$, a contradiction! Because fewer than $m/2$ slots are occupied, at least one of these $\lfloor m/2 \rfloor + 1 > m/2$ distinct probed slots must be empty. $\blacksquare$

---

### 5.4. Double Hashing

**Double Hashing** eliminates **both** primary and secondary clustering by making the probe step size itself a function of key $k$ via a **second independent hash function** $h_2(k)$:

$$h(k, i) = \big(h_1(k) + i \cdot h_2(k)\big) \bmod m, \qquad i = 0, 1, \dots, m-1$$

Two keys that collide at the same initial slot $h_1(k_1) = h_1(k_2)$ almost certainly obtain different jump strides $h_2(k_1) \neq h_2(k_2)$, yielding $\Theta(m^2)$ distinct probe sequences that closely match theoretical **Ideal Uniform Hashing** ($\mathbb{E}[\text{probes}_{\text{unsuccessful}}] \approx \frac{1}{1 - \alpha}$).

For Double Hashing to remain sound and probe every slot in $\{0, \dots, m-1\}$, $h_2(k)$ **must satisfy two strict invariants**:
1. **Never Zero ($h_2(k) \neq 0$):** If $h_2(k) = 0$, then $h(k, i) = h_1(k)$ for all $i \ge 0$, trapping the algorithm in an infinite loop on the very first slot!
2. **Relatively Prime to $m$ ($\gcd(h_2(k), m) = 1$):** By modular number theory, $i \cdot h_2(k) \bmod m$ generates a full permutation of all $m$ slots if and only if $\gcd(h_2(k), m) = 1$.

**Standard Construction:** Choose table capacity $m$ to be **prime**, pick a slightly smaller prime $q < m$ (e.g., the largest prime below $m$), and define:

$$h_1(k) = k \bmod m, \qquad h_2(k) = q - (k \bmod q)$$

Observe that $k \bmod q \in \{0, 1, \dots, q-1\}$, so $h_2(k) \in \{1, 2, \dots, q\} \subseteq \{1, \dots, m-1\}$. Because $m$ is prime, every integer in $\{1, \dots, m-1\}$ satisfies $\gcd(h_2(k), m) = 1$ automatically! *(Alternative power-of-2 variant: choose $m = 2^p$ and force $h_2(k)$ to be an **odd** integer $2r + 1$, since every odd number is coprime to $2^p$.)*

---

### 5.5. Complete Python Implementation: `OpenAddressingHashTable`

Note how our implementation below handles **both** active resizing and **in-place tombstone compaction**: if `_used / _m` exceeds `max_load_factor` mostly due to accumulated `_TOMBSTONE` markers while live keys `_n` remain sparse, rehashing to the *same* capacity purges all tombstones without runaway memory growth!

```python
from typing import Any, List, Optional, Tuple


def _is_prime(num: int) -> bool:
    if num < 2:
        return False
    if num in (2, 3):
        return True
    if num % 2 == 0 or num % 3 == 0:
        return False
    d = 5
    while d * d <= num:
        if num % d == 0 or num % (d + 2) == 0:
            return False
        d += 6
    return True


def _next_prime(at_least: int) -> int:
    candidate = max(2, at_least)
    if candidate > 2 and candidate % 2 == 0:
        candidate += 1
    while not _is_prime(candidate):
        candidate += 2 if candidate > 2 else 1
    return candidate


def _prev_prime(below: int) -> int:
    candidate = below - 1
    while candidate >= 2:
        if _is_prime(candidate):
            return candidate
        candidate -= 1
    raise ValueError("No prime smaller than bound.")


class _Tombstone:
    """Unique sentinel marking a lazily deleted slot in Open Addressing."""

    def __repr__(self) -> str:
        return "<TOMBSTONE>"


_TOMBSTONE = _Tombstone()


class OpenAddressingHashTable:
    """
    Open Addressing Hash Table supporting Linear Probing ('linear') and
    Double Hashing ('double') with _TOMBSTONE lazy deletion and dynamic rehashing.
    """

    def __init__(
        self,
        initial_capacity: int = 11,
        mode: str = "double",
        max_load_factor: float = 0.66,
    ) -> None:
        if mode not in ("linear", "double"):
            raise ValueError("mode must be 'linear' or 'double'")
        self._mode: str = mode
        self._m: int = _next_prime(max(5, initial_capacity))
        self._q: int = _prev_prime(self._m)  # Secondary prime q < m
        self._max_load: float = max_load_factor
        self._slots: List[Any] = [None] * self._m
        self._n: int = 0     # Number of live (key, value) entries
        self._used: int = 0  # Live entries + _TOMBSTONE slots

    def _h1(self, key: Any) -> int:
        return hash(key) % self._m

    def _step(self, key: Any) -> int:
        if self._mode == "linear":
            return 1
        # Double Hashing: h2(k) = q - (hash(k) mod q) in [1 .. q], coprime to prime m
        return self._q - (hash(key) % self._q)

    def __len__(self) -> int:
        return self._n

    @property
    def load_factor(self) -> float:
        return self._n / self._m

    @property
    def effective_load(self) -> float:
        """Fraction of non-None slots (live + tombstones) governing probe cost."""
        return self._used / self._m

    def _find_slot(self, key: Any) -> Tuple[bool, int]:
        """
        Probe for `key`. Returns `(True, index)` if found; otherwise returns
        `(False, insert_index)` pointing to the first encountered _TOMBSTONE
        (if any) or the terminating None slot.
        """
        first_tombstone: Optional[int] = None
        h1 = self._h1(key)
        step = self._step(key)
        for i in range(self._m):
            idx = (h1 + i * step) % self._m
            entry = self._slots[idx]
            if entry is None:
                target = first_tombstone if first_tombstone is not None else idx
                return False, target
            if entry is _TOMBSTONE:
                if first_tombstone is None:
                    first_tombstone = idx
            elif entry[0] == key:
                return True, idx
        if first_tombstone is not None:
            return False, first_tombstone
        raise RuntimeError("Hash table overflow")

    def contains(self, key: Any) -> bool:
        found, _ = self._find_slot(key)
        return found

    __contains__ = contains

    def get(self, key: Any, default: Any = None) -> Any:
        found, idx = self._find_slot(key)
        return self._slots[idx][1] if found else default

    def __getitem__(self, key: Any) -> Any:
        found, idx = self._find_slot(key)
        if not found:
            raise KeyError(key)
        return self._slots[idx][1]

    def put(self, key: Any, value: Any) -> None:
        if (self._used + 1) / self._m > self._max_load:
            # Grow if live load is high; otherwise compact tombstones in place!
            next_m = (
                _next_prime(2 * self._m)
                if (self._n + 1) / self._m > (self._max_load / 2)
                else self._m
            )
            self._rehash(next_m)

        found, idx = self._find_slot(key)
        if found:
            self._slots[idx] = (key, value)
            return
        if self._slots[idx] is None:
            self._used += 1  # Reclaiming a _TOMBSTONE keeps _used unchanged!
        self._slots[idx] = (key, value)
        self._n += 1

    __setitem__ = put

    def remove(self, key: Any) -> Any:
        found, idx = self._find_slot(key)
        if not found:
            raise KeyError(key)
        _, old_val = self._slots[idx]
        self._slots[idx] = _TOMBSTONE  # Preserve downstream probe chains
        self._n -= 1
        return old_val

    __delitem__ = remove

    def _rehash(self, new_capacity: int) -> None:
        active_pairs = [
            slot for slot in self._slots
            if slot is not None and slot is not _TOMBSTONE
        ]
        self._m = new_capacity
        self._q = _prev_prime(self._m)
        self._slots = [None] * self._m
        self._n = 0
        self._used = 0  # Every tombstone is cleanly eliminated!
        for k, v in active_pairs:
            self.put(k, v)


# Verify the exact collision + tombstone scenario (10, 17, 24 mod 7 == 3)
oa = OpenAddressingHashTable(initial_capacity=7, mode="linear", max_load_factor=0.90)
oa.put(10, "A")
oa.put(17, "B")
oa.put(24, "C")
assert oa.remove(17) == "B"
assert oa[24] == "C"              # Survives across _TOMBSTONE at slot 4
oa.put(24, "C_NEW")               # Updates slot 5 in place (no duplicate at slot 4!)
assert len(oa) == 2 and oa[24] == "C_NEW"
oa.put(31, "D")                   # Reclaims _TOMBSTONE at slot 4
assert len(oa) == 3 and oa[31] == "D"
```

---

## 6. Dynamic Rehashing, Amortized $O(1)$ Analysis & Python `dict` Internals

### 6.1. Load Factor Thresholds & Why Rehashing Cannot Just `memcpy`

As $n$ grows into a fixed-capacity table of size $m$, $\alpha = n / m$ climbs and performance degrades. To sustain $O(1)$ expected operations, a hash table monitors $\alpha$ and triggers **Dynamic Rehashing** whenever $\alpha > \alpha_{\max}$:

- **Separate Chaining Threshold:** Typically $\alpha_{\max} = 0.75$ (used by Java `HashMap`) or $1.0$.
- **Open Addressing Threshold:** Because probe lengths blow up as $\frac{1}{1-\alpha}$ (or $\frac{1}{(1-\alpha)^2}$ for Linear Probing), open-addressed tables enforce stricter thresholds: $\alpha_{\max} < 0.50$ for Quadratic Probing and **$\alpha_{\max} = \frac{2}{3} \approx 0.66$** in CPython's `dict` (measured against `live + tombstones`).

> **Why Can't Resizing Simply Copy Array Slots (`memcpy`) Like a Dynamic `list`?**  
> In a dynamic array, element `A[i]` stays at index `i` when capacity doubles from $m$ to $2m$. In a hash table, a key's bucket depends on modulo $m$: $z \bmod 7 = 3$ might map to $z \bmod 17 = 10$ after resizing from $m = 7$ to $m' = 17$! Therefore, rehashing **must allocate a fresh array of capacity $m' \approx 2m$ and re-insert every live key using the new compression map** (which simultaneously purges all `_TOMBSTONE` markers in Open Addressing).

---

### 6.2. Proof of Amortized $O(1)$ Insertion Cost

A single `_rehash` operation re-inserts all $n$ active keys, costing **$\Theta(n)$ worst-case time** on that individual `put` call. Why, then, do we state that insertion takes **$O(1)$ amortized expected time**?

**Proof via the Accounting (Banker's) Method:**
Suppose the table doubles its capacity ($m' \ge 2m$) whenever $n$ reaches $\alpha_{\max} m$. Immediately after a rehash into capacity $m'$, the table holds $n = \alpha_{\max} m \le \frac{1}{2} \alpha_{\max} m'$ elements — meaning **at least $\frac{1}{2}\alpha_{\max} m' = \Theta(n)$ new insertions must occur** before the next rehash to capacity $2m'$ can trigger!

Assign **3 computational credits** (where 1 credit pays for one $O(1)$ expected bucket insertion) to every `put(k, v)` call:
1. **1 credit** pays immediately to hash and insert the new pair $(k, v)$ into the current table.
2. **1 credit** is deposited into a savings account attached to this newly inserted element, pre-paying for its own future re-insertion during the next table doubling.
3. **1 credit** is donated to one of the $\le n_{\text{old}}$ veteran elements that were already sitting in the table since the previous rehash (which spent their savings during that rehash).

By the time the table reaches $\alpha_{\max} m'$ elements ($2 n_{\text{old}}$ items), the $n_{\text{old}}$ newly arrived elements have accumulated $2 \cdot n_{\text{old}}$ banked credits — **exact payment to re-hash and re-insert all $2 n_{\text{old}}$ elements into the doubled table** with zero debt! Equivalently, summing over $N$ insertions from an initially tiny table:

$$T_{\text{total}}(N) = \underbrace{\sum_{i=1}^{N} O(1)}_{\text{normal inserts}} + \underbrace{\sum_{k=0}^{\lfloor \log_2 N \rfloor} O(2^k)}_{\text{geometric rehashes}} = O(N) + O(2N) = O(N) \implies \frac{T_{\text{total}}(N)}{N} = \mathbf{O(1)} \text{ amortized.}$$

---

### 6.3. Inside CPython's Modern Compact `dict` (Python 3.6+)

Python's built-in `dict` (and module/class attribute namespaces `__dict__`) is arguably the most heavily executed data structure in the entire Python runtime. Prior to Python 3.6, CPython stored an open-addressed table as a **single sparse array** of $m = 2^k$ 24-byte `PyDictKeyEntry` structs `(hash, key_ptr, value_ptr)` (on 64-bit machines). Because $\alpha \le 2/3$, at least $33\%\text{--}66\%$ of those heavy 24-byte rows sat completely empty, wasting RAM, hurting cache density, and scrambling iteration order.

In Python 3.6 (designed by Raymond Hettinger and standardized as a language guarantee in Python 3.7), CPython revolutionized `dict` by splitting storage into **two decoupled arrays**:

1. **`dk_indices` (Sparse Hash Index Table of size $m = 2^k$):** A tiny array of **signed integers** storing only *slot offsets* into `dk_entries` (plus `-1` for `DKIX_EMPTY` and `-2` for `DKIX_DUMMY` tombstone). Crucially, the integer width adapts dynamically to $m$: **1 byte (`int8_t`)** when $m \le 128$, **2 bytes (`int16_t`)** up to $m \le 32{,}768$, **4 bytes (`int32_t`)** up to $2^{31}$, and 8 bytes only above that!
2. **`dk_entries` (Dense Append-Only Entry Array of capacity $\lfloor \frac{2}{3} m \rfloor$):** Stores the actual 24-byte `(me_hash, me_key, me_value)` records packed back-to-back in **exact chronological insertion order**!

Suppose we execute `d = {"VND": 25400, "USD": 1, "EUR": 0.92}` in an $m = 8$ compact dictionary where `"VND"` hashes to slot `5`, `"USD"` to slot `1`, and `"EUR"` collides at `5` and probes to slot `6`:

```text
1) Sparse Hash Table: dk_indices (m = 8 slots x 1 byte each = ONLY 8 BYTES!)
   Slot:     0     1     2     3     4     5     6     7
          +-----+-----+-----+-----+-----+-----+-----+-----+
   Value: | -1  |  1  | -1  | -1  | -1  |  0  |  2  | -1  |   (-1 = EMPTY, -2 = DUMMY)
          +-----+--+--+-----+-----+-----+--+--+--+--+-----+
                   |                       |     |
      +------------+      +----------------+     |
      |                   |                      |
      v                   v                      v
2) Dense Insertion-Ordered Table: dk_entries (24 bytes per active slot)
   Idx   me_hash (8B)         me_key (8B)   me_value (8B)
  +---+--------------------+-------------+---------------+
  | 0 | 0x61a8f9102b3c4d15 |   ->"VND"   |   -> 25400    |  <-- 1st inserted
  +---+--------------------+-------------+---------------+
  | 1 | 0x29f10c847e11ab01 |   ->"USD"   |   -> 1        |  <-- 2nd inserted
  +---+--------------------+-------------+---------------+
  | 2 | 0x9c04e2318fa70045 |   ->"EUR"   |   -> 0.92     |  <-- 3rd inserted
  +---+--------------------+-------------+---------------+
```

**Three Engineering Wins of CPython's Compact `dict`:**
- **25%–30% Memory Reduction:** Empty hash buckets now waste only **1 to 4 bytes** in `dk_indices` instead of **24 bytes**!
- **Guaranteed Insertion Order & Blazing Iteration:** Iterating `for k, v in d.items():` no longer skips across sparse empty hash buckets — it scans the contiguous `dk_entries` array sequentially (`0, 1, 2, ...`), maximizing CPU prefetcher throughput!
- **Bit-Perturbation Probing on Power-of-2 Masks:** Why doesn't CPython suffer from the power-of-2 low-bit trap ($m = 2^k$, mask `m - 1`)? Because CPython caches the full 64-bit `me_hash` (avoiding expensive `__eq__` calls whenever `entry.me_hash != target_hash`!) and feeds **all 64 higher-order bits** into the probe recurrence:
  ```python
  m, hash_val = 8, hash("NEU")
  mask = m - 1
  j = hash_val & mask
  perturb = abs(hash_val)
  # On each collision step:
  perturb >>= 5
  j = (5 * j + 1 + perturb) & mask
  ```
  Even when two keys share identical low $k$ bits, their differing upper bits (`perturb`) immediately steer them onto diverging probe paths!

---

### 6.4. Comprehensive Comparison: Separate Chaining vs Open Addressing vs AVL / Red-Black Tree

| Evaluation Dimension | Hash Table (Separate Chaining) | Hash Table (Open Addressing) | Self-Balancing BST (AVL / Red-Black) |
| :--- | :--- | :--- | :--- |
| **Search / Insert / Delete (Expected)** | **$O(1)$** (at $\alpha = O(1)$) | **$O(1)$** (at $\alpha \le 0.66$) | $O(\log n)$ |
| **Search / Insert / Delete (Worst-Case)** | $\Theta(n)$ *(or $O(\log n)$ if treeified)* | $\Theta(n)$ (if all keys collide) | **$O(\log n)$ deterministic** |
| **Key Type Requirement** | Equality (`==`) + `hash()` | Equality (`==`) + `hash()` | Total Ordering (`<`, `==`) |
| **Sorted Traversal & Range Queries** | Unsupported ($O(n \log n)$ external sort) | Unsupported ($O(n \log n)$ external sort) | **Native $O(n)$ in-order; $O(\log n + k)$ range** |
| **Min / Max / Predecessor / Successor** | $O(n)$ full scan | $O(n)$ full scan | **$O(\log n)$** (or $O(1)$ cached min/max) |
| **Load Factor Sensitivity** | Graceful degradation even if $\alpha > 1$ | **Sharp cliff as $\alpha \to 1$** ($\alpha \le 0.66$ critical) | Not applicable (1 node per item) |
| **Deletion Mechanism** | Direct list unlink (no tombstones) | **Requires `_TOMBSTONE` lazy deletion** | Tree node removal + rotations |
| **CPU Cache Locality & Memory Overhead** | Moderate/Low (pointer chasing in chains) | **Excellent** (contiguous flat array / compact `dict`) | Low (3 pointers + balance factor per node) |
| **Ideal Workload** | Write/delete-heavy maps with unpredictable load spikes | High-speed in-memory caches, Python `dict`, symbol tables | Ordered indexes, financial order books, real-time SLA systems intolerant of rehash pauses |

---

## 7. Practical Finance & E-Commerce Application: Real-Time Payment Deduplication & Rolling-Window Fraud Velocity Aggregator

### 7.1. Problem Context

In modern digital banking and e-commerce checkout gateways (processing QR payments, e-wallets, and credit cards at tens of thousands of requests per second), two real-time integrity hazards arise simultaneously:
1. **Duplicate Payment Submissions:** Mobile network timeouts or impatient double-clicks frequently resubmit an identical payment request within seconds (either replaying the same `idempotency_key` or sending a duplicate `(customer_id, merchant_id, amount_vnd)` payload within a 60-second deduplication TTL). Charging the customer twice causes severe regulatory and chargeback penalties.
2. **Card-Testing & Account-Takeover Velocity Fraud:** When fraudsters compromise an account, they rapidly fire multiple transactions across distinct e-commerce merchants within a short **5-minute (300-second) rolling session window**.

Scanning a relational database or a raw log list of the last $W$ transactions on every incoming payment would cost $O(W)$ per event — collapsing throughput under peak flash-sale traffic. By pairing **Hash Tables (`dict`)** for $O(1)$ state indexing with **FIFO Sliding Queues (`collections.deque`)** for $O(1)$ amortized expiration, every transaction is validated, deduplicated, and risk-scored in **$O(1)$ amortized expected time**!

---

### 7.2. Production-Grade Python Implementation

```python
from collections import deque
from dataclasses import dataclass, field
from typing import Deque, Dict, List, Tuple


@dataclass(frozen=True)
class PaymentEvent:
    """Immutable payment event (hashable value object)."""
    tx_id: str
    timestamp: float          # UNIX epoch timestamp in seconds
    customer_id: str
    merchant_id: str
    amount_vnd: int
    idempotency_key: str


@dataclass
class CustomerWindowStats:
    """Per-customer rolling 5-minute risk aggregates stored in a Hash Map."""
    tx_count: int = 0
    total_amount_vnd: int = 0
    # Reference-counted hash map of merchant_id -> active tx count in window
    merchant_counts: Dict[str, int] = field(default_factory=dict)

    @property
    def distinct_merchants(self) -> int:
        return len(self.merchant_counts)


class FraudAndDedupEngine:
    """
    O(1) amortized real-time duplicate payment guard and sliding-window
    fraud velocity aggregator powered by Hash Tables + Deques.
    """

    def __init__(
        self,
        dedup_ttl_sec: float = 60.0,
        session_window_sec: float = 300.0,
        max_tx_per_window: int = 5,
        max_amount_vnd: int = 50_000_000,
        max_distinct_merchants: int = 3,
    ) -> None:
        self.dedup_ttl = dedup_ttl_sec
        self.window_sec = session_window_sec
        self.max_tx = max_tx_per_window
        self.max_amount = max_amount_vnd
        self.max_merchants = max_distinct_merchants

        # Hash maps for O(1) duplicate payment lookup
        self._seen_idem_keys: Dict[str, Tuple[str, float]] = {}
        self._seen_payloads: Dict[Tuple[str, str, int], Tuple[str, float]] = {}
        self._dedup_queue: Deque[Tuple[float, str, Tuple[str, str, int]]] = deque()

        # Hash map + deque for O(1) rolling-window customer velocity tracking
        self._customer_stats: Dict[str, CustomerWindowStats] = {}
        self._window_queue: Deque[PaymentEvent] = deque()

    def _evict_expired(self, now: float) -> None:
        """Amortized O(1) eviction: each accepted event enters and leaves each deque once."""
        while self._dedup_queue and (now - self._dedup_queue[0][0]) > self.dedup_ttl:
            ts, idem_k, payload_k = self._dedup_queue.popleft()
            if self._seen_idem_keys.get(idem_k, ("", -1.0))[1] == ts:
                del self._seen_idem_keys[idem_k]
            if self._seen_payloads.get(payload_k, ("", -1.0))[1] == ts:
                del self._seen_payloads[payload_k]

        while self._window_queue and (now - self._window_queue[0].timestamp) > self.window_sec:
            old_ev = self._window_queue.popleft()
            stats = self._customer_stats[old_ev.customer_id]
            stats.tx_count -= 1
            stats.total_amount_vnd -= old_ev.amount_vnd

            # Decrement reference count in merchant hash map; delete at zero!
            remaining = stats.merchant_counts[old_ev.merchant_id] - 1
            if remaining == 0:
                del stats.merchant_counts[old_ev.merchant_id]
            else:
                stats.merchant_counts[old_ev.merchant_id] = remaining

            if stats.tx_count == 0:
                del self._customer_stats[old_ev.customer_id]

    def process_payment(self, event: PaymentEvent) -> Dict[str, object]:
        self._evict_expired(event.timestamp)
        # Composite tuple key (immutable -> hashable!)
        payload_sig = (event.customer_id, event.merchant_id, event.amount_vnd)

        # 1. O(1) Duplicate / Replay Guard
        if event.idempotency_key in self._seen_idem_keys:
            orig_tx, _ = self._seen_idem_keys[event.idempotency_key]
            return {
                "tx_id": event.tx_id,
                "status": "REJECTED_DUPLICATE_IDEMPOTENCY_KEY",
                "original_tx": orig_tx,
            }

        if payload_sig in self._seen_payloads:
            orig_tx, _ = self._seen_payloads[payload_sig]
            return {
                "tx_id": event.tx_id,
                "status": "REJECTED_DUPLICATE_PAYLOAD",
                "original_tx": orig_tx,
            }

        # Register deduplication fingerprints
        self._seen_idem_keys[event.idempotency_key] = (event.tx_id, event.timestamp)
        self._seen_payloads[payload_sig] = (event.tx_id, event.timestamp)
        self._dedup_queue.append((event.timestamp, event.idempotency_key, payload_sig))

        # 2. O(1) Rolling Customer Session Aggregation
        stats = self._customer_stats.setdefault(event.customer_id, CustomerWindowStats())
        stats.tx_count += 1
        stats.total_amount_vnd += event.amount_vnd
        stats.merchant_counts[event.merchant_id] = (
            stats.merchant_counts.get(event.merchant_id, 0) + 1
        )
        self._window_queue.append(event)

        # 3. O(1) Fraud Rule Evaluation
        alerts: List[str] = []
        if stats.tx_count > self.max_tx:
            alerts.append(f"HIGH_VELOCITY({stats.tx_count} tx/5min)")
        if stats.total_amount_vnd > self.max_amount:
            alerts.append(f"SPEND_SPIKE({stats.total_amount_vnd:,} VND)")
        if stats.distinct_merchants > self.max_merchants:
            alerts.append(f"MERCHANT_SPRAY({stats.distinct_merchants} merchants)")

        return {
            "tx_id": event.tx_id,
            "status": "FLAGGED_FRAUD_REVIEW" if alerts else "APPROVED",
            "window_tx_count": stats.tx_count,
            "window_spend_vnd": stats.total_amount_vnd,
            "distinct_merchants": stats.distinct_merchants,
            "alerts": alerts,
        }


if __name__ == "__main__":
    engine = FraudAndDedupEngine()
    events = [
        PaymentEvent("TX-101", 1000.0, "CUST-01", "SHOPEE_GLOBAL", 12_000_000, "IDEM-1"),
        # 2.5s later: double-click sends new idempotency key with identical payload!
        PaymentEvent("TX-102", 1002.5, "CUST-01", "SHOPEE_GLOBAL", 12_000_000, "IDEM-2"),
        PaymentEvent("TX-103", 1015.0, "CUST-01", "LAZADA_MALL",   18_000_000, "IDEM-3"),
        PaymentEvent("TX-104", 1030.0, "CUST-01", "TRAVELOKA",     15_000_000, "IDEM-4"),
        # Rapid 4th distinct merchant pushing 5-min spend to 53,000,000 > 50,000,000!
        PaymentEvent("TX-105", 1045.0, "CUST-01", "APPLE_STORE",    8_000_000, "IDEM-5"),
        # 400s after TX-101: both 60s dedup TTL and 300s risk window have cleanly expired!
        PaymentEvent("TX-106", 1400.0, "CUST-01", "SHOPEE_GLOBAL", 12_000_000, "IDEM-6"),
    ]
    for ev in events:
        res = engine.process_payment(ev)
        print(f"{res['tx_id']}: {res['status']} | alerts={res.get('alerts', [])}")
```

**Complexity Highlight:** Why do we use a reference-counted dictionary `merchant_counts: Dict[str, int]` inside `CustomerWindowStats` rather than a plain `set`? Because if `"CUST-01"` pays `"SHOPEE_GLOBAL"` at $t = 1000$ and again at $t = 1100$, evicting the first payment at $t = 1301$ must **not** remove `"SHOPEE_GLOBAL"` from the active merchant set while the $t = 1100$ payment is still inside the window! Reference counting in a hash map maintains exact distinct-merchant cardinality `len(stats.merchant_counts)` in **$O(1)$ expected time** on both arrival and eviction.

---

## 8. Summary Checklist & Analytical Review Questions

### 8.1. Mastery Checklist

- [ ] Can I contrast the Map ADT complexities across unsorted lists, sorted arrays, AVL/Red-Black trees, Direct-Address Tables, and Hash Tables?
- [ ] Can I explain the two-stage hash pipeline ($h_1$ Hash Code + $h_2$ Compression) and evaluate a string's **Polynomial Rolling Hash via Horner's Rule** in $\Theta(L)$ time?
- [ ] Can I explain why prime moduli prevent common-factor clustering in Division compression and how **MAD** achieves universal collision bounds $\le 1/m$?
- [ ] Can I state Python's `__eq__` / `__hash__` contract and prove why mutating a dictionary key breaks lookup invariants?
- [ ] Can I apply the **Birthday Paradox** to explain why collisions appear around $n \approx 1.18\sqrt{m}$ and derive $\Theta(1 + \alpha)$ expected cost for **Separate Chaining** under SUHA?
- [ ] Can I trace **Linear Probing**, **Quadratic Probing**, and **Double Hashing**, distinguish primary vs secondary clustering, and trace **`_TOMBSTONE` lazy deletion** (including duplicate prevention during `put`)?
- [ ] Can I prove **amortized $O(1)$ insertion** across dynamic rehashing and sketch CPython's two-array (`dk_indices` + `dk_entries`) compact `dict` architecture?

---

### 8.2. Analytical & Trace Review Questions

1. **Multi-Strategy Collision & Tombstone Trace:**  
   Consider an empty open-addressed hash table of prime capacity $m = 11$ with primary hash $h_1(k) = k \bmod 11$.  
   *(a)* Insert the key sequence `[22, 1, 13, 11, 24, 33, 18, 42]` using **Linear Probing** $h(k, i) = (h_1(k) + i) \bmod 11$, then execute `remove(11)`, `remove(24)`, `get(33)`, and `put(33, "UPDATED")`. Draw the final array showing exact `_TOMBSTONE` locations and count the exact probes made by `get(33)` and `put(33, "UPDATED")`.  
   *(b)* Repeat the initial 8 insertions using **Quadratic Probing** $h(k, i) = (h_1(k) + i^2) \bmod 11$ and **Double Hashing** with $h_2(k) = 7 - (k \bmod 7)$. Compare the total collision probes required across all three methods.

2. **Horner's Rule & Common-Factor Compression Trap:**  
   *(a)* Hand-compute the Polynomial Rolling Hash of `"NEU"` using base $a = 31$ (`'N'=78, 'E'=69, 'U'=85`) via Horner's Rule and verify it differs from `"UEN"`.  
   *(b)* Suppose an ERP system assigns numeric invoice keys that are always multiples of `25` (`2500, 2525, 2550, ...`) and compresses them with $h(k) = k \bmod 1000$. What fraction of the $1{,}000$ buckets can ever receive an entry, and how does switching to $m = 1009$ or MAD fix this?

3. **Python Hashability Contract Debugging:**  
   A junior developer writes the following `Account` class and uses instances inside a `set`:
   ```python
   class Account:
       def __init__(self, code: str, balance: int) -> None:
           self.code = code.upper()
           self.balance = balance

       def __eq__(self, other: object) -> bool:
           return isinstance(other, Account) and self.code == other.code

       def __hash__(self) -> int:
           return hash((self.code, self.balance))
   ```
   Identify **two distinct bugs** violating Python's hashability contract in this class (one occurring immediately even without mutation, and a second if `acc.balance += 500` is executed after inserting `acc` into a `set`), and write the corrected implementation.

4. **Birthday Paradox & Capacity Sizing:**  
   A payment switch expects up to $n = 50{,}000$ concurrent active session tokens.  
   *(a)* Using $P(\text{collision}) \approx 1 - e^{-n(n-1)/(2m)}$, how large would $m$ need to be merely to keep the probability of **even a single collision** below $1\%$? Explain why allocating such an $m$ is impractical and unnecessary.  
   *(b)* What prime capacity $m$ should you allocate instead to keep $\alpha \le 0.66$ in Open Addressing, and what is the resulting expected probe count under Double Hashing ($\approx \frac{1}{1-\alpha}$)?

5. **Quadratic Probing Failure Mode when $m$ Is Composite or $\alpha \ge 0.5$:**  
   Consider a table of composite size $m = 12$ using Quadratic Probing $h(k, i) = (h'(k) + i^2) \bmod 12$. List the entire set of distinct slots reachable from home bucket $h'(k) = 0$ for all $i \ge 0$. Construct an explicit configuration with only **4 occupied slots** ($\alpha = 4/12 = 0.33 < 0.5$) where inserting a 5th key with $h'(k) = 0$ fails completely! Explain which hypothesis of the Quadratic Probing Theorem was violated.

6. **CPython Compact `dict` Memory Math:**  
   Compare the memory consumed by the hash table arrays (excluding Python key/value heap objects themselves) on a 64-bit platform when storing $n = 80$ entries inside a table of capacity $m = 128$:  
   *(a)* Pre-Python 3.6 classic sparse table (`128` slots $\times$ `24` bytes per entry).  
   *(b)* Modern Python 3.6+ compact `dict` (`dk_indices` of `128` 1-byte `int8_t` integers + `dk_entries` allocated for $\lfloor \frac{2}{3} \times 128 \rfloor = 85$ dense `24`-byte entries). Compute the exact percentage of table memory saved!

7. **Architectural Trade-Off — Hash Table vs Balanced BST under Real-Time SLAs:**  
   You are designing the core in-memory matching engine of a stock exchange that must (i) match incoming limit orders against the **best available bid/ask price**, (ii) query all orders priced between `24,500 VND` and `25,000 VND`, and (iii) guarantee a strict **worst-case tail latency $< 5\,\mu\text{s}$** on *every* single order without occasional millisecond spikes from full-table rehashing or adversarial hash collisions. Should you index price levels with a Hash Table or an AVL / Red-Black Tree (potentially paired with a Hash Table on `order_id` for $O(1)$ cancellations)? Justify your hybrid architecture!

---

> © 2026 Dr. Minh Duc Vu – Faculty of Data Science and Artificial Intelligence, National Economics University (NEU).
