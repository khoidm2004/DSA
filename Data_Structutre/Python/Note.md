# Data Structures in Python

A practical reference: definition, Python example, and when to use each structure.

---

## Initialize with starting values

Use a literal when the values are already known.

```python
# List
nums = [10, 20, 30]

# Dict
roman = {
    "I": 1,
    "V": 5,
    "X": 10,
}

# Dict with close → open pairs (Valid Parentheses)
pairs = {")": "(", "]": "[", "}": "{"}

# Set
seen = {"I", "V", "X"}

# Tuple
pair = (1, 2)
```

- Write `pairs = {")": "("}` with `:` between key and value, and `,` between pairs.
- `roman["I"]` and `roman.get("I")` both return `5`.
- `dict.get` returns `None` when the key is missing.
- An empty `{}` is a dict. An empty set is `set()`.

---

## 1. List (Array)

**Definition:** An ordered, index-based collection of elements. Access by index is O(1); insert/delete in the middle is O(n). Python’s built-in dynamic array is `list`.

**Example:**

```python
# Init with known values
nums = [10, 20, 30]
matrix = [[1, 2], [3, 4]]

# Access
nums[0]                          # 10
len(nums)                        # 3

# Ends — add / remove
nums.append(40)                  # [10, 20, 30, 40]  add back   O(1)
nums.pop()                       # 40 → [10, 20, 30] remove back O(1)
nums.insert(0, 5)                # [5, 10, 20, 30]   add front  O(n)
nums.pop(0)                      # 5  → [10, 20, 30] remove front O(n)

# Middle
del nums[1]                      # remove item at index 1
# or: nums.pop(1)

# Find index
arr = [10, 20, 30, 20]
arr.index(20)                    # 1 (first only)
# last index:
len(arr) - 1 - arr[::-1].index(20)  # 3
next(i for i, n in enumerate(arr) if n > 15)  # 1

# Reverse
a = [1, 2, 3]
a.reverse()                      # [3, 2, 1] — mutates same list
b = [1, 2, 3]
list(reversed(b))                # [3, 2, 1] — new list
b[::-1]                          # [3, 2, 1] — slice copy

# Stack (fast) vs queue-on-list (pop(0) is slow)
stack = [1, 2, 3]
stack.append(4)
stack.pop()                      # LIFO — O(1)

queue = [1, 2, 3]
queue.append(4)                  # enqueue
queue.pop(0)                     # dequeue — works, but O(n)
# Prefer collections.deque for real queues
```

**Useful methods:**

| Method                              | What it does          | Mutates? | Returns        | Time |
| ----------------------------------- | --------------------- | -------- | -------------- | ---- |
| `lst[i]` / `len(lst)`               | Access / size         | No       | Value / number | O(1) |
| `append(item)`                      | Add to **back**       | Yes      | `None`         | O(1) |
| `pop()`                             | Remove from **back**  | Yes      | Removed item   | O(1) |
| `insert(0, item)`                   | Add to **front**      | Yes      | `None`         | O(n) |
| `pop(0)`                            | Remove from **front** | Yes      | Removed item   | O(n) |
| `pop(i)` / `del lst[i]`             | Remove at index       | Yes      | Item / —       | O(n) |
| `index(value)`                      | First index of value  | No       | Index or error | O(n) |
| `reverse()`                         | Reverse in place      | Yes      | `None`         | O(n) |
| `lst[::-1]` / `list(reversed(lst))` | Reverse copy          | No       | New list       | O(n) |

**Notes:**

- Prefer `pop()` over `pop(0)` when possible — front ops reindex every element (**O(n)**).
- `reverse()` mutates in place. Use `lst[::-1]` to keep the original.
- `append`/`pop` → stack (LIFO). For FIFO, use `collections.deque`.

**Usage:**

- Indexed lists and iteration
- Stacks (`append`/`pop`) and simple queues (`deque`)
- Finding positions, reversing order, dynamic collections

---

## 2. String (`str`)

**Definition:** An **immutable** sequence of characters. Index access is O(1). Any “change” creates a **new** string.

> Strings are not lists, but many methods feel similar (`find`, `slice`, `in`).

**Example:**

```python
# Init with known values
s = "Hello"
word = "catalogue"

len(s)       # 5
s[0]         # "H"
s[1]         # "e"

# Strings are immutable — methods return NEW strings
t = s.lower()  # "hello"
print(s)       # "Hello" — original unchanged
```

**Useful methods:**

| Method                | Description              | Example                                | Typical time |
| --------------------- | ------------------------ | -------------------------------------- | ------------ |
| `len(s)`              | Number of characters     | `len("hi")` → `2`                      | O(1)         |
| `s[i]`                | Char at index            | `"cat"[1]` → `"a"`                     | O(1)         |
| `find(sub)`           | First index of substring | `"hello".find("ll")` → `2`             | O(n·m)       |
| `rfind(sub)`          | Last index of substring  | `"aba".rfind("a")` → `2`               | O(n·m)       |
| `in`                  | Contains substring?      | `"a" in "cat"` → `True`                | O(n·m)       |
| `startswith(pre)`     | Starts with prefix?      | `"flower".startswith("flow")`          | O(m)         |
| `endswith(suf)`       | Ends with suffix?        | `"flight".endswith("ght")`             | O(m)         |
| `s[start:end]`        | Substring `[start, end)` | `"hello"[1:4]` → `"ell"`               | O(k)         |
| `split(sep)`          | String → list            | `"a,b,c".split(",")` → `["a","b","c"]` | O(n)         |
| `join`                | List → string            | `"-".join(["a","b"])` → `"a-b"`        | O(n)         |
| `strip()`             | Remove edge whitespace   | `"  hi  ".strip()` → `"hi"`            | O(n)         |
| `lower()` / `upper()` | Case copy                | `"Hi".lower()` → `"hi"`                | O(n)         |
| `replace(a, b)`       | Replace all matches      | `"aa".replace("a","b")` → `"bb"`       | O(n)         |
| `*`                   | Repeat string            | `"ab" * 3` → `"ababab"`                | O(n·len)     |
| `+` / `f"..."`        | Combine strings          | `"a" + "b"` → `"ab"`                   | O(n)         |

```python
word = "catalogue"

word.find("log")          # 3
"cat" in word             # True
word.startswith("cata")   # True
word.endswith("ogue")     # True
word[:3]                  # "cat"
list(word)                # ["c","a","t","a","l","o","g","u","e"]

# Reverse a string
reversed_word = word[::-1]  # "euogolatacs"

# Common LeetCode patterns
chars = list("flower")      # char list for in-place style work
rebuilt = "".join(chars)    # back to string

# Compare / sort
"apple" < "banana"          # True (lexicographic)
sorted(["dog", "cat"])      # ["cat", "dog"]
```

**Important notes:**

- **Immutable:** `s[0] = "x"` raises `TypeError`; use slice + concat or a list of chars.
- Building a string with `result += ch` in a loop can be **O(n²)**; prefer `chars.append` then `"".join(chars)`.
- Prefer `find` over `index` when missing is possible (`find` returns `-1`, `index` raises).

**Usage:**

- Text processing, parsing, validation
- Prefix / suffix checks (`startswith` / `endswith`)
- Palindrome, anagram, LCP problems
- Convert with `list` / `join` when you need list methods (`reverse`, `sort`, `map`)

---

## 3. Stack (LIFO)

**Definition:** Last-In, First-Out structure. Only the top element is accessible. Push and pop are O(1).

**Example:**

```python
# Init with known values (list as stack)
stack_items = ["(", "[", "{"]
stack_items.append(")")
stack_items.pop()  # ")"

class Stack:
    def __init__(self):
        self.items = []

    def push(self, item):
        self.items.append(item)

    def pop(self):
        return self.items.pop() if self.items else None

    def peek(self):
        return self.items[-1] if self.items else None

    def is_empty(self):
        return len(self.items) == 0

stack = Stack()
stack.push("a")
stack.push("b")
stack.pop()  # "b"
```

**Usage:**

- Undo/redo history
- Expression parsing and bracket matching
- DFS (depth-first search) call simulation
- Browser back-button history

---

## 4. Queue (FIFO)

**Definition:** First-In, First-Out structure. Enqueue at the back, dequeue from the front. Ideal for ordered processing.

**Example:**

```python
from collections import deque

# Init with known values
queue_items = deque([1, 2, 3])
queue_items.append(4)     # enqueue
queue_items.popleft()     # dequeue → 1

class Queue:
    def __init__(self):
        self.items = deque()

    def enqueue(self, item):
        self.items.append(item)

    def dequeue(self):
        return self.items.popleft() if self.items else None

    def peek(self):
        return self.items[0] if self.items else None

    def is_empty(self):
        return len(self.items) == 0

queue = Queue()
queue.enqueue(1)
queue.enqueue(2)
queue.dequeue()  # 1
```

**Usage:**

- Task / job scheduling
- BFS (breadth-first search)
- Print / request queues
- Message buffers

---

## 5. Linked List

**Definition:** A sequence of nodes where each node holds a value and a pointer to the next (and optionally previous) node. Insert/delete at known positions is O(1); random access is O(n).

**Example:**

```python
class ListNode:
    def __init__(self, value, next=None):
        self.value = value
        self.next = next

# Init with known values: 1 → 2 → 3
head = ListNode(1, ListNode(2, ListNode(3)))

class LinkedList:
    def __init__(self):
        self.head = None

    def prepend(self, value):
        self.head = ListNode(value, self.head)

    def append(self, value):
        node = ListNode(value)
        if not self.head:
            self.head = node
            return
        curr = self.head
        while curr.next:
            curr = curr.next
        curr.next = node

    def to_list(self):
        result = []
        curr = self.head
        while curr:
            result.append(curr.value)
            curr = curr.next
        return result

lst = LinkedList()
lst.prepend(2)
lst.prepend(1)
lst.append(3)  # [1, 2, 3]
```

**Usage:**

- Frequent insert/delete at the beginning
- Implementing stacks, queues, LRU caches
- When you do not need random index access

---

## 6. Doubly Linked List

**Definition:** Like a linked list, but each node has both `prev` and `next` pointers, allowing bidirectional traversal.

**Example:**

```python
class DoublyNode:
    def __init__(self, value, prev=None, next=None):
        self.value = value
        self.prev = prev
        self.next = next

# Init with known values: 1 <-> 2 <-> 3
a = DoublyNode(1)
b = DoublyNode(2)
c = DoublyNode(3)
a.next, b.prev, b.next, c.prev = b, a, c, b

class DoublyLinkedList:
    def __init__(self):
        self.head = None
        self.tail = None

    def append(self, value):
        node = DoublyNode(value)
        if not self.tail:
            self.head = self.tail = node
            return
        node.prev = self.tail
        self.tail.next = node
        self.tail = node

    def remove(self, node):
        if node.prev:
            node.prev.next = node.next
        else:
            self.head = node.next
        if node.next:
            node.next.prev = node.prev
        else:
            self.tail = node.prev
```

**Usage:**

- LRU / MRU caches
- Browser history (forward & back)
- Deques (double-ended queues)

---

## 7. Dict (Hash Map / Dictionary)

**Definition:** A collection of **key → value** pairs. Each key is unique. Lookup, insert, and delete are average **O(1)** via hashing. In Python, use the built-in `dict`.

**Why use `dict`?**
| Feature | `dict` |
|---------|--------|
| Key types | Hashable types (str, int, tuple, …) |
| Key order | Insertion order guaranteed (3.7+) |
| Size | `len(d)` |
| Performance | Excellent for frequent add/remove |

**Example:**

```python
# Empty
user_ages = {}

# Init with known pairs
pairs = {")": "(", "]": "[", "}": "{"}
roman = {"I": 1, "V": 5, "X": 10}

pairs[")"]      # "("
")" in pairs    # True
pairs.get("]")  # "["

# Insert / update
user_ages["Alice"] = 30
user_ages["Bob"] = 25
user_ages["Alice"] = 31  # overwrites — keys are unique

# Retrieve value by key
user_ages.get("Alice")   # 31
user_ages.get("Eve")     # None
user_ages["Alice"]       # 31 (KeyError if missing)

# Check key exists
"Bob" in user_ages       # True

# Delete
del user_ages["Bob"]
# or: user_ages.pop("Bob", None)

# Size & clear
len(user_ages)           # 1
user_ages.clear()

# Iterate (preserves insertion order)
scores = {"alice": 100, "bob": 90}

for key, value in scores.items():
    print(key, value)

scores.keys()
scores.values()
scores.items()
```

**Key methods:**
| Method | Description | Returns |
|--------|-------------|---------|
| `d[key] = value` / `update` | Insert or update | — |
| `d.get(key, default)` | Retrieve value | Value or default |
| `key in d` | Check if key exists | `bool` |
| `del d[key]` / `pop(key)` | Remove a key–value pair | — / value |
| `clear()` | Remove all pairs | `None` |
| `len(d)` | Number of pairs | `int` |
| `keys()` / `values()` / `items()` | Iterate | Views |

**Common patterns:**

```python
from collections import defaultdict, Counter

# Frequency counter
def count_chars(s: str) -> dict[str, int]:
    freq: dict[str, int] = {}
    for ch in s:
        freq[ch] = freq.get(ch, 0) + 1
    return freq
# or: Counter(s) / defaultdict(int)

# Memoization / cache
from functools import lru_cache

@lru_cache(None)
def fib(n: int) -> int:
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)
```

**Usage:**

- Caching / memoization
- Counting frequencies (char/word counts)
- Fast lookups by ID or any hashable key
- Graph adjacency lists (`dict[str, list[str]]`)
- Symbol tables / indexes

---

## 8. Set (`set`)

**Definition:** Unordered collection of unique values. Average O(1) add, membership, and delete.

**Example:**

```python
# Init with known values
opens = {"(", "[", "{"}
closes = {")", "]", "}"}
print(")" in closes)  # True

ids = set()
ids.add(1)
ids.add(2)
ids.add(1)  # ignored — already present

print(2 in ids)  # True
ids.discard(1)
print(len(ids))  # 1
```

**Usage:**

- Removing duplicates
- Membership checks
- Visited-node tracking in graph algorithms
- Intersection / union (`&`, `|`, `-`)

---

## 9. Tree (General / N-ary)

**Definition:** Hierarchical structure of nodes with one root; each node has zero or more children. No cycles.

**Example:**

```python
class TreeNode:
    def __init__(self, value):
        self.value = value
        self.children = []

    def add_child(self, child):
        self.children.append(child)

# Init with known values
root = TreeNode("Company")
eng = TreeNode("Engineering")
sales = TreeNode("Sales")
root.add_child(eng)
root.add_child(sales)
eng.add_child(TreeNode("Frontend"))
eng.add_child(TreeNode("Backend"))
```

**Usage:**

- File systems / folder trees
- Org charts
- DOM / UI component trees
- Nested categories

---

## 10. Binary Tree

**Definition:** A tree where each node has at most two children: left and right.

**Example:**

```python
class BinaryTreeNode:
    def __init__(self, value):
        self.value = value
        self.left = None
        self.right = None

# Init with known values
root = BinaryTreeNode(1)
root.left = BinaryTreeNode(2)
root.right = BinaryTreeNode(3)
root.left.left = BinaryTreeNode(4)
```

**Usage:**

- Foundation for BST, heaps, expression trees
- Hierarchical binary relationships
- Divide-and-conquer structures

---

## 11. Binary Search Tree (BST)

**Definition:** A binary tree where for every node: left subtree values < node value < right subtree values. Search, insert, delete average O(log n); worst O(n) if skewed.

**Example:**

```python
class BSTNode:
    def __init__(self, value):
        self.value = value
        self.left = None
        self.right = None

class BST:
    def __init__(self):
        self.root = None

    def insert(self, value):
        node = BSTNode(value)
        if not self.root:
            self.root = node
            return
        curr = self.root
        while True:
            if value < curr.value:
                if not curr.left:
                    curr.left = node
                    return
                curr = curr.left
            else:
                if not curr.right:
                    curr.right = node
                    return
                curr = curr.right

    def search(self, value):
        curr = self.root
        while curr:
            if value == curr.value:
                return True
            curr = curr.left if value < curr.value else curr.right
        return False

# Init from known values
bst = BST()
for value in [50, 30, 70]:
    bst.insert(value)
bst.search(30)  # True
```

**Usage:**

- Sorted data with dynamic insert/delete
- Range queries
- Ordered maps/sets (when balanced)

---

## 12. Heap / Priority Queue

**Definition:** A complete binary tree that satisfies the heap property (min-heap: parent ≤ children; max-heap: parent ≥ children). Get-min/max is O(1); insert/extract is O(log n).

**Example (Min-Heap with `heapq`):**

```python
import heapq

# Init with known values, then heapify
heap = [5, 1, 3]
heapq.heapify(heap)  # [1, 5, 3]
heapq.heappop(heap)  # 1

# Or start empty and push
heap = []
heapq.heappush(heap, 5)
heapq.heappush(heap, 1)
heapq.heappush(heap, 3)
heapq.heappop(heap)  # 1

# Custom MinHeap (array-backed)
class MinHeap:
    def __init__(self):
        self.data = []

    def _parent(self, i):
        return (i - 1) // 2

    def _left(self, i):
        return 2 * i + 1

    def _right(self, i):
        return 2 * i + 2

    def insert(self, val):
        self.data.append(val)
        i = len(self.data) - 1
        while i > 0 and self.data[self._parent(i)] > self.data[i]:
            p = self._parent(i)
            self.data[i], self.data[p] = self.data[p], self.data[i]
            i = p

    def extract_min(self):
        if not self.data:
            return None
        if len(self.data) == 1:
            return self.data.pop()
        minimum = self.data[0]
        self.data[0] = self.data.pop()
        self._heapify(0)
        return minimum

    def _heapify(self, i):
        l, r = self._left(i), self._right(i)
        smallest = i
        if l < len(self.data) and self.data[l] < self.data[smallest]:
            smallest = l
        if r < len(self.data) and self.data[r] < self.data[smallest]:
            smallest = r
        if smallest != i:
            self.data[i], self.data[smallest] = self.data[smallest], self.data[i]
            self._heapify(smallest)

    def peek(self):
        return self.data[0] if self.data else None
```

**Usage:**

- Priority queues / task schedulers
- Dijkstra’s / Prim’s algorithms
- Top-K elements
- Event simulation by time

---

## 13. Graph

**Definition:** A set of vertices (nodes) connected by edges. Can be directed/undirected, weighted/unweighted. Represented as adjacency list or matrix.

**Example (Adjacency List):**

```python
from collections import deque

# Init with known adjacency list
adj = {
    "A": ["B", "C"],
    "B": ["D"],
    "C": [],
    "D": [],
}
adj["A"]  # ["B", "C"]

class Graph:
    def __init__(self):
        self.adj: dict[str, list[str]] = {}

    def add_vertex(self, v):
        self.adj.setdefault(v, [])

    def add_edge(self, frm, to, undirected=True):
        self.add_vertex(frm)
        self.add_vertex(to)
        self.adj[frm].append(to)
        if undirected:
            self.adj[to].append(frm)

    def neighbors(self, v):
        return self.adj.get(v, [])

    def bfs(self, start):
        visited = {start}
        order = []
        q = deque([start])
        while q:
            v = q.popleft()
            order.append(v)
            for n in self.neighbors(v):
                if n not in visited:
                    visited.add(n)
                    q.append(n)
        return order

g = Graph()
g.add_edge("A", "B")
g.add_edge("A", "C")
g.add_edge("B", "D")
g.bfs("A")  # ["A", "B", "C", "D"]
```

**Usage:**

- Social networks / friendships
- Maps & routing
- Dependency graphs
- Recommendation systems

---

## 14. Trie (Prefix Tree)

**Definition:** A tree where each edge represents a character; paths from root spell strings. Optimized for prefix search and autocomplete.

**Example:**

```python
class TrieNode:
    def __init__(self):
        self.children: dict[str, TrieNode] = {}
        self.is_end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        node = self.root
        for ch in word:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
        node.is_end = True

    def search(self, word):
        node = self.root
        for ch in word:
            if ch not in node.children:
                return False
            node = node.children[ch]
        return node.is_end

    def starts_with(self, prefix):
        node = self.root
        for ch in prefix:
            if ch not in node.children:
                return False
            node = node.children[ch]
        return True

    def words_with_prefix(self, prefix):
        node = self.root
        for ch in prefix:
            if ch not in node.children:
                return []
            node = node.children[ch]

        result = []

        def dfs(curr, path):
            if curr.is_end:
                result.append(path)
            for ch, child in curr.children.items():
                dfs(child, path + ch)

        dfs(node, prefix)
        return result

    def get_all_words(self):
        return self.words_with_prefix("")

# Init from known words
trie = Trie()
for word in ["cat", "cats", "catalogue", "car"]:
    trie.insert(word)

trie.search("cat")              # True
trie.starts_with("cat")         # True
trie.words_with_prefix("cat")   # ["cat", "cats", "catalogue"]
```

**How auto-retrieve works:**

1. Walk down the Trie following the prefix (`c → a → t`)
2. From that node, DFS every branch
3. Whenever `is_end is True`, push the built string into the result

**Usage:**

- Autocomplete / typeahead (`words_with_prefix`)
- Spell checkers
- IP routing / dictionary lookup
- Word games (Boggle, Scrabble)

---

## 15. Deque (Double-Ended Queue)

**Definition:** A queue that supports insert and remove at both ends in O(1) (with a proper implementation).

**Example:**

```python
from collections import deque

# Init with known values
dq = deque([1, 2, 3])
dq.append(4)       # push back  → [1, 2, 3, 4]
dq.appendleft(0)   # push front → [0, 1, 2, 3, 4]
dq.pop()           # pop back  → 4
dq.popleft()       # pop front → 0

# Custom wrapper
class Deque:
    def __init__(self):
        self.items = deque()

    def push_front(self, item):
        self.items.appendleft(item)

    def push_back(self, item):
        self.items.append(item)

    def pop_front(self):
        return self.items.popleft() if self.items else None

    def pop_back(self):
        return self.items.pop() if self.items else None

    def peek_front(self):
        return self.items[0] if self.items else None

    def peek_back(self):
        return self.items[-1] if self.items else None
```

**Usage:**

- Sliding window maximum/minimum
- Palindrome checks
- Work-stealing schedulers
- Undo buffers with both ends

> Note: Prefer `collections.deque` over `list` for true O(1) ends (`list` front ops are O(n)).

---

## 16. Hash Table (custom / chaining)

**Definition:** Maps keys to values via a hash function into buckets. Collisions handled by chaining or open addressing. Average O(1) ops.

**Example:**

```python
class HashTable:
    def __init__(self, size=53):
        self.size = size
        self.buckets = [[] for _ in range(size)]

    def _hash(self, key: str) -> int:
        total = 0
        PRIME = 31
        for ch in key[:100]:
            total = (total * PRIME + ord(ch)) % self.size
        return total

    def set(self, key: str, value):
        index = self._hash(key)
        bucket = self.buckets[index]
        for i, (k, _) in enumerate(bucket):
            if k == key:
                bucket[i] = (key, value)
                return
        bucket.append((key, value))

    def get(self, key: str):
        index = self._hash(key)
        for k, v in self.buckets[index]:
            if k == key:
                return v
        return None

# Init with known pairs
table = HashTable()
for key, value in {"apple": 3, "banana": 5}.items():
    table.set(key, value)
table.get("apple")  # 3
```

**Usage:**

- Implementing `dict`/`set` internals
- Caching layers
- Symbol tables in compilers
- Fast associative lookups

---

## Summary Table

| Data Structure        | Ordered?     | Duplicates? | Avg Access | Avg Insert | Avg Delete | Best For                       | Python Built-in     |
| --------------------- | ------------ | ----------- | ---------- | ---------- | ---------- | ------------------------------ | ------------------- |
| List                  | Yes          | Yes         | O(1)       | O(n)\*     | O(n)\*     | Indexed lists, iteration       | `list`              |
| String                | Yes          | Yes (chars) | O(1) char  | O(n)†      | O(n)†      | Text, parsing, prefix/suffix   | `str`               |
| Stack                 | Yes          | Yes         | O(1) top   | O(1)       | O(1)       | Undo, DFS, parsing             | via `list`          |
| Queue                 | Yes          | Yes         | O(1) front | O(1)       | O(1)       | BFS, scheduling                | `collections.deque` |
| Linked List           | Yes          | Yes         | O(n)       | O(1)\*\*\* | O(1)\*\*\* | Frequent head insert/delete    | custom              |
| Doubly Linked List    | Yes          | Yes         | O(n)       | O(1)\*\*\* | O(1)\*\*\* | LRU cache, bidirectional walk  | custom              |
| Dict (`dict`)         | No\*\*\*\*   | Keys unique | O(1)       | O(1)       | O(1)       | Key–value lookup, cache        | `dict`              |
| Set (`set`)           | No\*\*\*\*   | No          | O(1)       | O(1)       | O(1)       | Uniqueness, membership         | `set`               |
| Tree (N-ary)          | Hierarchical | Yes         | O(n)       | O(1) child | O(n)       | Hierarchies, FS, DOM           | custom              |
| Binary Tree           | Hierarchical | Yes         | O(n)       | O(1) child | O(n)       | Binary hierarchies             | custom              |
| BST                   | Sorted       | Policy      | O(log n)   | O(log n)   | O(log n)   | Sorted dynamic data            | custom              |
| Heap / Priority Queue | Partial      | Yes         | O(1) peek  | O(log n)   | O(log n)   | Priority tasks, Top-K          | `heapq`             |
| Graph                 | N/A          | Edges vary  | O(V+E)     | O(1) edge  | O(E)       | Networks, routing, deps        | custom              |
| Trie                  | Prefix       | N/A         | O(L)       | O(L)       | O(L)       | Autocomplete, dictionaries     | custom              |
| Deque                 | Yes          | Yes         | O(1) ends  | O(1) ends  | O(1) ends  | Sliding window, both-end ops   | `collections.deque` |
| Hash Table            | No           | Keys unique | O(1)       | O(1)       | O(1)       | Associative arrays (low-level) | custom / `dict`     |

\* List insert/delete in the middle is O(n); append is amortized O(1).  
\*\*\* At a known node / head (not by value search).  
\*\*\* Python `dict`/`set` preserve insertion order (3.7+), but are not sorted by key/value.  
† Strings are immutable — “insert/delete” means building a new string (usually O(n)).  
`L` = length of the string/key.

---

## Quick Decision Guide

| Need                         | Prefer            |
| ---------------------------- | ----------------- |
| Fast index access            | list              |
| Text / characters            | str               |
| Unique values only           | set               |
| Key → value lookup           | dict              |
| Undo / reverse order         | Stack / list      |
| Process in arrival order     | deque (queue)     |
| Priority-based processing    | heapq             |
| Prefix / autocomplete        | Trie              |
| Relationships / networks     | Graph             |
| Sorted inserts & searches    | BST (balanced)    |
| Frequent insert at both ends | deque / Doubly LL |
| Cache with eviction (LRU)    | OrderedDict / DLL |
