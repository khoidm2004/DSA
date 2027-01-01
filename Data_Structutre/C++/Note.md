# Data Structures in C++

A practical reference: definition, C++ example, and when to use each structure.

---

## Initialize with starting values

Use a brace initializer when the values are already known. Each map entry is a `{key, value}` pair. Each section below also has its own init example.

```cpp
#include <deque>
#include <list>
#include <queue>
#include <stack>
#include <string>
#include <unordered_map>
#include <unordered_set>
#include <vector>

// 1. Vector
std::vector<int> nums = {10, 20, 30};

// 2. String
std::string s = "([])";

// 3. Stack — vector is easy to init; std::stack can wrap a deque
std::vector<char> stackItems = {'(', '[', '{'};
std::stack<char> st(std::deque<char>{'(', '[', '{'});

// 4. Queue
std::deque<int> queueItems = {1, 2, 3};

// 6. Doubly linked list
std::list<int> dll = {1, 2, 3};

// 7. Map with char keys — matches s[i]
std::unordered_map<char, int> romanMap = {
    {'I', 1},
    {'V', 5},
    {'X', 10},
};

// Map with close → open pairs (Valid Parentheses)
std::unordered_map<char, char> pairs = {
    {')', '('},
    {']', '['},
    {'}', '{'},
};

// Map with string keys
std::unordered_map<std::string, int> ages = {
    {"Alice", 30},
    {"Bob", 25},
};

// 8. Set
std::unordered_set<char> opens = {'(', '[', '{'};
std::unordered_set<int> seen = {1, 2, 3};

// 12. Min-heap from known values
std::vector<int> heapValues = {5, 1, 3};
std::priority_queue<int, std::vector<int>, std::greater<int>> pq(
    heapValues.begin(), heapValues.end());

// 13. Graph adjacency list
std::unordered_map<std::string, std::vector<std::string>> adj = {
    {"A", {"B", "C"}},
    {"B", {"D"}},
};

// 15. Deque
std::deque<int> dq = {1, 2, 3};
```

Linked list, trees, BST, trie, and custom hash table are built with nodes or `insert` / `set`. See the init example in each of those sections.

- `romanMap['I']` returns `1`. The lookup key type must match the map key type.
- `s[i]` is a `char`, so use `unordered_map<char, int>` and char keys like `'I'`.
- `"I"` is a `std::string`. It does not initialize `unordered_map<char, int>`.
- `"I": 1` is not C++ map syntax. Use `{'I', 1}` or `{"Alice", 30}`.

---

## 1. Array / `vector`

**Definition:** An ordered, index-based collection of elements stored in contiguous memory. Access by index is O(1); insert/delete in the middle is O(n). Prefer `std::vector` for dynamic size; raw arrays/`std::array` for fixed size.

**Init with known values:**

```cpp
#include <vector>

std::vector<int> nums = {10, 20, 30};
std::vector<std::vector<int>> matrix = {{1, 2}, {3, 4}};
```

**Example:**

```cpp
#include <vector>
#include <algorithm>
#include <iostream>

// Init with known values
std::vector<int> nums = {10, 20, 30};
std::vector<std::vector<int>> matrix = {{1, 2}, {3, 4}};

// Access
nums[0];                         // 10
nums.size();                     // 3

// Ends — add / remove
nums.push_back(40);              // {10, 20, 30, 40}  add back   O(1) amortized
nums.pop_back();                 // 40 → {10, 20, 30} remove back O(1)
nums.insert(nums.begin(), 5);    // {5, 10, 20, 30}   add front  O(n)
nums.erase(nums.begin());        // 5  → {10, 20, 30} remove front O(n)

// Middle
nums.erase(nums.begin() + 1);    // remove item at index 1

// Find index
std::vector<int> arr = {10, 20, 30, 20};
auto it = std::find(arr.begin(), arr.end(), 20);
int idx = it - arr.begin();      // 1
auto rit = std::find(arr.rbegin(), arr.rend(), 20);
int last = arr.rend() - rit - 1; // 3

// Reverse
std::vector<int> a = {1, 2, 3};
std::reverse(a.begin(), a.end()); // {3, 2, 1} — mutates
std::vector<int> b = {1, 2, 3};
std::vector<int> rev(b.rbegin(), b.rend()); // copy reverse

// Stack (fast) vs queue-on-vector (erase front is slow)
std::vector<int> stack = {1, 2, 3};
stack.push_back(4);
stack.pop_back();                // LIFO — O(1)

std::vector<int> queue = {1, 2, 3};
queue.push_back(4);              // enqueue
queue.erase(queue.begin());      // dequeue — works, but O(n)
// Prefer std::queue / std::deque for real queues
```

**Useful methods:**

| Method                | What it does          | Mutates? | Returns      | Time   |
| --------------------- | --------------------- | -------- | ------------ | ------ |
| `v[i]` / `size()`     | Access / size         | No       | Value / size | O(1)   |
| `push_back(item)`     | Add to **back**       | Yes      | void         | O(1)\* |
| `pop_back()`          | Remove from **back**  | Yes      | void         | O(1)   |
| `insert(begin, item)` | Add to **front**      | Yes      | iterator     | O(n)   |
| `erase(begin)`        | Remove from **front** | Yes      | iterator     | O(n)   |
| `erase(begin+i)`      | Remove at index       | Yes      | iterator     | O(n)   |
| `std::find`           | First occurrence      | No       | iterator     | O(n)   |
| `std::reverse`        | Reverse in place      | Yes      | void         | O(n)   |

**Notes:**

- Prefer `pop_back` over `erase(begin)` — front ops shift every element (**O(n)**).
- `push_back`/`pop_back` → stack (LIFO). For FIFO, use `std::queue` or `std::deque`.
- `*` `push_back` is amortized O(1) (occasional reallocation).

**Usage:**

- Indexed lists and iteration
- Stacks (`push_back`/`pop_back`) and simple queues (`deque`)
- Finding positions, reversing order, dynamic collections

---

## 2. String (`std::string`)

**Definition:** A mutable sequence of characters (unlike TS/Python strings). Index access is O(1). Modifications can happen in place; some ops still create copies.

> Many methods feel similar to arrays (`find`, `substr`, `+=`).

**Init with known values:**

```cpp
#include <string>

std::string s = "([])";
std::string word = "flower";
```

**Example:**

```cpp
#include <string>
#include <algorithm>

// Init with known values
std::string s = "Hello";
std::string word = "catalogue";
s.size();        // 5
s[0];            // 'H'
s[1];            // 'e'

// C++ strings are mutable
s[0] = 'h';       // "hello"
std::string t = s;
std::transform(t.begin(), t.end(), t.begin(), ::tolower);
```

**Useful methods:**

| Method                | Description              | Example                              | Typical time |
| --------------------- | ------------------------ | ------------------------------------ | ------------ |
| `size()` / `length()` | Number of characters     | `"hi".size()` → `2`                  | O(1)         |
| `s[i]` / `at(i)`      | Char at index            | `"cat"[1]` → `'a'`                   | O(1)         |
| `find(sub)`           | First index of substring | `"hello".find("ll")` → `2`           | O(n·m)       |
| `rfind(sub)`          | Last index of substring  | `"aba".rfind("a")` → `2`             | O(n·m)       |
| `find != npos`        | Contains substring?      | `s.find("a") != npos`                | O(n·m)       |
| compare / starts with | Prefix check             | `s.compare(0, pre.size(), pre) == 0` | O(m)         |
| `substr(pos, len)`    | Substring                | `"hello".substr(1, 3)` → `"ell"`     | O(k)         |
| split (manual)        | String → tokens          | via `stringstream` / loops           | O(n)         |
| `+` / `+=` / `append` | Combine                  | `"a" + "b"` → `"ab"`                 | O(n)         |

```cpp
#include <string>
#include <vector>
#include <algorithm>

std::string word = "catalogue";

word.find("log");                          // 3
word.find("cat") != std::string::npos;     // true
word.compare(0, 4, "cata") == 0;           // true (starts with)
word.size() >= 4 && word.compare(word.size() - 4, 4, "ogue") == 0; // ends with
word.substr(0, 3);                         // "cat"

// Char vector
std::vector<char> chars(word.begin(), word.end());
std::string rebuilt(chars.begin(), chars.end());

// Reverse a string
std::string reversed = word;
std::reverse(reversed.begin(), reversed.end());

// Compare / sort
"apple" < "banana";                        // true
std::vector<std::string> words = {"dog", "cat"};
std::sort(words.begin(), words.end());     // {"cat", "dog"}
```

**Important notes:**

- C++ `std::string` **is mutable** (`s[0] = 'x'` works).
- Prefer `+=` / `reserve` when building in a loop to avoid repeated reallocations.
- `find` returns `std::string::npos` when not found.

**Usage:**

- Text processing, parsing, validation
- Prefix / suffix checks
- Palindrome, anagram, LCP problems
- Convert with iterators when you need algorithm methods (`reverse`, `sort`)

---

## 3. Stack (LIFO)

**Definition:** Last-In, First-Out structure. Only the top element is accessible. Push and pop are O(1).

**Init with known values:**

```cpp
#include <deque>
#include <stack>
#include <vector>

// Vector as stack — easiest brace init
std::vector<char> stackItems = {'(', '[', '{'};

// std::stack from known values (C++17)
std::stack<char> st(std::deque<char>{'(', '[', '{'});
st.top();  // '{'
```

**Example:**

```cpp
#include <stack>
#include <string>
#include <vector>

// Init with known values (vector as stack)
std::vector<char> stackItems = {'(', '[', '{'};
stackItems.push_back(')');
stackItems.pop_back();  // ')'

// Built-in
std::stack<std::string> st;
st.push("a");
st.push("b");
st.pop();            // removes "b"
st.top();            // "a"
st.empty();

// Custom wrapper
template <typename T>
class Stack {
  std::vector<T> items;
public:
  void push(const T& item) { items.push_back(item); }
  void pop() { if (!items.empty()) items.pop_back(); }
  T* peek() { return items.empty() ? nullptr : &items.back(); }
  bool isEmpty() const { return items.empty(); }
};
```

**Usage:**

- Undo/redo history
- Expression parsing and bracket matching
- DFS (depth-first search) call simulation
- Browser back-button history

---

## 4. Queue (FIFO)

**Definition:** First-In, First-Out structure. Enqueue at the back, dequeue from the front. Ideal for ordered processing.

**Init with known values:**

```cpp
#include <deque>
#include <queue>

std::deque<int> queueItems = {1, 2, 3};
std::queue<int> q(queueItems);
q.front();  // 1
```

**Example:**

```cpp
#include <deque>
#include <queue>

// Init with known values
std::deque<int> queueItems = {1, 2, 3};
queueItems.push_back(4);   // enqueue
queueItems.pop_front();    // dequeue → 1

std::queue<int> q;
q.push(1);           // enqueue
q.push(2);
q.front();           // 1
q.pop();             // dequeue (void — removes front)
q.empty();

// Custom wrapper
template <typename T>
class Queue {
  std::queue<T> items;
public:
  void enqueue(const T& item) { items.push(item); }
  void dequeue() { if (!items.empty()) items.pop(); }
  T* peek() { return items.empty() ? nullptr : &items.front(); }
  bool isEmpty() const { return items.empty(); }
};
```

**Usage:**

- Task / job scheduling
- BFS (breadth-first search)
- Print / request queues
- Message buffers

---

## 5. Linked List

**Definition:** A sequence of nodes where each node holds a value and a pointer to the next (and optionally previous) node. Insert/delete at known positions is O(1); random access is O(n). STL: `std::forward_list` / `std::list`.

**Init with known values:**

```cpp
// Needs ListNode from the example below
// 1 → 2 → 3
auto* head = new ListNode<int>(1, new ListNode<int>(2, new ListNode<int>(3)));
```

**Example:**

```cpp
template <typename T>
struct ListNode {
  T value;
  ListNode* next;
  ListNode(T v, ListNode* n = nullptr) : value(v), next(n) {}
};

// Init with known values: 1 → 2 → 3
auto* head = new ListNode<int>(1, new ListNode<int>(2, new ListNode<int>(3)));

template <typename T>
class LinkedList {
public:
  ListNode<T>* head = nullptr;

  void prepend(T value) {
    head = new ListNode<T>(value, head);
  }

  void append(T value) {
    auto* node = new ListNode<T>(value);
    if (!head) { head = node; return; }
    auto* curr = head;
    while (curr->next) curr = curr->next;
    curr->next = node;
  }

  // Remember to free nodes when done (or use unique_ptr)
};
```

**Usage:**

- Frequent insert/delete at the beginning
- Implementing stacks, queues, LRU caches
- When you do not need random index access

---

## 6. Doubly Linked List

**Definition:** Like a linked list, but each node has both `prev` and `next` pointers, allowing bidirectional traversal. STL: `std::list`.

**Init with known values:**

```cpp
#include <list>

std::list<int> dll = {1, 2, 3};
```

**Example:**

```cpp
#include <list>

// Init with known values
std::list<int> dll = {1, 2, 3};
dll.push_back(4);
dll.push_front(0);
dll.pop_back();

template <typename T>
struct DoublyNode {
  T value;
  DoublyNode* prev = nullptr;
  DoublyNode* next = nullptr;
  DoublyNode(T v) : value(v) {}
};

template <typename T>
class DoublyLinkedList {
public:
  DoublyNode<T>* head = nullptr;
  DoublyNode<T>* tail = nullptr;

  void append(T value) {
    auto* node = new DoublyNode<T>(value);
    if (!tail) { head = tail = node; return; }
    node->prev = tail;
    tail->next = node;
    tail = node;
  }

  void remove(DoublyNode<T>* node) {
    if (node->prev) node->prev->next = node->next;
    else head = node->next;
    if (node->next) node->next->prev = node->prev;
    else tail = node->prev;
    delete node;
  }
};
```

**Usage:**

- LRU / MRU caches
- Browser history (forward & back)
- Deques (double-ended queues)

---

## 7. Map / Unordered Map (Hash Map / Dictionary)

**Definition:** A collection of **key → value** pairs. Each key is unique.

- `std::unordered_map` — hash table, average **O(1)** lookup/insert/delete
- `std::map` — balanced BST (red-black), **O(log n)**, keys sorted

**Why `unordered_map` vs `map`?**
| | `unordered_map` | `map` |
|---|-------|-------------------|
| Order | Unordered | Sorted by key |
| Avg ops | O(1) | O(log n) |
| Key requirement | Hashable | Comparable (`<`) |
| Best for | Fast lookup | Ordered traversal / ranges |

**Init with known values:**

```cpp
#include <string>
#include <unordered_map>

// close → open, for Valid Parentheses
std::unordered_map<char, char> pairs = {
    {')', '('},
    {']', '['},
    {'}', '{'},
};

std::unordered_map<char, int> roman = {
    {'I', 1},
    {'V', 5},
    {'X', 10},
};

std::unordered_map<std::string, int> scores = {
    {"alice", 100},
    {"bob", 90},
};

pairs[')'];       // '('
pairs.count(']'); // 1
```

**Example:**

```cpp
#include <unordered_map>
#include <string>

std::unordered_map<std::string, int> userAges;

// Init with known pairs
std::unordered_map<char, char> pairs = {
    {')', '('},
    {']', '['},
    {'}', '{'},
};
std::unordered_map<std::string, int> scores = {
    {"alice", 100},
    {"bob", 90},
};

pairs[')'];     // '('
pairs.count(']');  // 1

// Insert / update
userAges["Alice"] = 30;
userAges["Bob"] = 25;
userAges["Alice"] = 31;  // overwrites

// Retrieve
userAges["Alice"];                    // 31 (inserts 0 if missing!)
auto it = userAges.find("Eve");
if (it != userAges.end()) it->second; // safer

// Check key exists
userAges.count("Bob");                // 1 or 0
userAges.find("Bob") != userAges.end();

// Delete
userAges.erase("Bob");

// Size & clear
userAges.size();
userAges.clear();

// Iterate
for (const auto& [key, value] : userAges) {
  // key, value
}
```

**Key methods:**
| Method | Description | Returns |
|--------|-------------|---------|
| `m[key] = value` / `insert` | Insert or update | ref / pair |
| `find(key)` | Retrieve iterator | iterator or `end` |
| `count(key)` | Check if key exists | `0` or `1` |
| `erase(key)` | Remove a key–value pair | size erased |
| `clear()` | Remove all pairs | void |
| `size()` | Number of pairs | size |

**Common patterns:**

```cpp
#include <unordered_map>
#include <string>

// Frequency counter
std::unordered_map<char, int> countChars(const std::string& s) {
  std::unordered_map<char, int> freq;
  for (char ch : s) freq[ch]++;
  return freq;
}

// Memoization / cache
std::unordered_map<int, int> cache;
int fib(int n) {
  if (n <= 1) return n;
  if (cache.count(n)) return cache[n];
  return cache[n] = fib(n - 1) + fib(n - 2);
}
```

**Usage:**

- Caching / memoization
- Counting frequencies (char/word counts)
- Fast lookups by ID or key
- Graph adjacency lists (`unordered_map<string, vector<string>>`)
- Symbol tables / indexes

---

## 8. Hash Set (`unordered_set` / `set`)

**Definition:** Collection of unique values. `unordered_set` average O(1) add/has/delete; `set` is ordered O(log n).

**Init with known values:**

```cpp
#include <unordered_set>

std::unordered_set<char> opens = {'(', '[', '{'};
std::unordered_set<char> closes = {')', ']', '}'};
std::unordered_set<int> seen = {1, 2, 3};

closes.count(')');  // 1
```

**Example:**

```cpp
#include <unordered_set>

// Init with known values
std::unordered_set<char> opens = {'(', '[', '{'};
std::unordered_set<char> closes = {')', ']', '}'};
closes.count(')');  // 1

std::unordered_set<int> ids;
std::unordered_set<int> ready = {1, 2, 3};
ids.insert(1);
ids.insert(2);
ids.insert(1);              // ignored

ids.count(2);               // 1 → true
ids.erase(1);
ids.size();                 // 1
```

**Usage:**

- Removing duplicates
- Membership checks
- Visited-node tracking in graph algorithms
- Intersection / union via algorithms / set ops

---

## 9. Tree (General / N-ary)

**Definition:** Hierarchical structure of nodes with one root; each node has zero or more children. No cycles.

**Init with known values:**

```cpp
// Needs TreeNode from the example below
TreeNode* root = new TreeNode("Company");
TreeNode* eng = new TreeNode("Engineering");
root->addChild(eng);
eng->addChild(new TreeNode("Frontend"));
```

**Example:**

```cpp
#include <vector>
#include <string>

struct TreeNode {
  std::string value;
  std::vector<TreeNode*> children;
  TreeNode(std::string v) : value(std::move(v)) {}
  void addChild(TreeNode* child) { children.push_back(child); }
};

// Init with known values
TreeNode* root = new TreeNode("Company");
TreeNode* eng = new TreeNode("Engineering");
TreeNode* sales = new TreeNode("Sales");
root->addChild(eng);
root->addChild(sales);
eng->addChild(new TreeNode("Frontend"));
eng->addChild(new TreeNode("Backend"));
```

**Usage:**

- File systems / folder trees
- Org charts
- DOM / UI component trees
- Nested categories

---

## 10. Binary Tree

**Definition:** A tree where each node has at most two children: left and right.

**Init with known values:**

```cpp
// Needs BinaryTreeNode from the example below
auto* root = new BinaryTreeNode<int>(1);
root->left = new BinaryTreeNode<int>(2);
root->right = new BinaryTreeNode<int>(3);
```

**Example:**

```cpp
template <typename T>
struct BinaryTreeNode {
  T value;
  BinaryTreeNode* left = nullptr;
  BinaryTreeNode* right = nullptr;
  BinaryTreeNode(T v) : value(v) {}
};

// Init with known values
auto* root = new BinaryTreeNode<int>(1);
root->left = new BinaryTreeNode<int>(2);
root->right = new BinaryTreeNode<int>(3);
root->left->left = new BinaryTreeNode<int>(4);
```

**Usage:**

- Foundation for BST, heaps, expression trees
- Hierarchical binary relationships
- Divide-and-conquer structures

---

## 11. Binary Search Tree (BST)

**Definition:** A binary tree where for every node: left subtree values < node value < right subtree values. Search, insert, delete average O(log n); worst O(n) if skewed. STL ordered containers (`map`/`set`) are balanced BSTs.

**Init with known values:**

```cpp
// Needs BST from the example below
BST bst;
for (int value : {50, 30, 70}) bst.insert(value);
bst.search(30);  // true
```

**Example:**

```cpp
struct BSTNode {
  int value;
  BSTNode* left = nullptr;
  BSTNode* right = nullptr;
  BSTNode(int v) : value(v) {}
};

class BST {
public:
  BSTNode* root = nullptr;

  void insert(int value) {
    auto* node = new BSTNode(value);
    if (!root) { root = node; return; }
    auto* curr = root;
    while (true) {
      if (value < curr->value) {
        if (!curr->left) { curr->left = node; return; }
        curr = curr->left;
      } else {
        if (!curr->right) { curr->right = node; return; }
        curr = curr->right;
      }
    }
  }

  bool search(int value) {
    auto* curr = root;
    while (curr) {
      if (value == curr->value) return true;
      curr = value < curr->value ? curr->left : curr->right;
    }
    return false;
  }
};

// Init from known values
BST bst;
for (int value : {50, 30, 70}) bst.insert(value);
bst.search(30);  // true
```

**Usage:**

- Sorted data with dynamic insert/delete
- Range queries
- Ordered maps/sets (when balanced — prefer `std::map`/`std::set`)

---

## 12. Heap / Priority Queue

**Definition:** A complete binary tree that satisfies the heap property (min-heap: parent ≤ children; max-heap: parent ≥ children). Get-min/max is O(1); insert/extract is O(log n). STL: `std::priority_queue` (max-heap by default).

**Init with known values:**

```cpp
#include <functional>
#include <queue>
#include <vector>

std::vector<int> heapValues = {5, 1, 3};
std::priority_queue<int, std::vector<int>, std::greater<int>> pq(
    heapValues.begin(), heapValues.end());
pq.top();  // 1
```

**Example (Min-Heap):**

```cpp
#include <queue>
#include <vector>
#include <functional>

// Init with known values
std::vector<int> heapValues = {5, 1, 3};
std::priority_queue<int, std::vector<int>, std::greater<int>> pq(
    heapValues.begin(), heapValues.end());
pq.top();   // 1
pq.pop();

// Or start empty and push
std::priority_queue<int, std::vector<int>, std::greater<int>> emptyPq;
emptyPq.push(5);

// Custom MinHeap (array-backed)
class MinHeap {
  std::vector<int> data;
  int parent(int i) { return (i - 1) / 2; }
  int left(int i) { return 2 * i + 1; }
  int right(int i) { return 2 * i + 2; }

public:
  void insert(int val) {
    data.push_back(val);
    int i = (int)data.size() - 1;
    while (i > 0 && data[parent(i)] > data[i]) {
      std::swap(data[i], data[parent(i)]);
      i = parent(i);
    }
  }

  int extractMin() {
    if (data.empty()) throw std::runtime_error("empty");
    if (data.size() == 1) {
      int v = data.back(); data.pop_back(); return v;
    }
    int minV = data[0];
    data[0] = data.back();
    data.pop_back();
    heapify(0);
    return minV;
  }

  void heapify(int i) {
    int l = left(i), r = right(i), smallest = i;
    if (l < (int)data.size() && data[l] < data[smallest]) smallest = l;
    if (r < (int)data.size() && data[r] < data[smallest]) smallest = r;
    if (smallest != i) {
      std::swap(data[i], data[smallest]);
      heapify(smallest);
    }
  }

  int peek() const { return data[0]; }
};
```

**Usage:**

- Priority queues / task schedulers
- Dijkstra’s / Prim’s algorithms
- Top-K elements
- Event simulation by time

---

## 13. Graph

**Definition:** A set of vertices (nodes) connected by edges. Can be directed/undirected, weighted/unweighted. Represented as adjacency list or matrix.

**Init with known values:**

```cpp
#include <string>
#include <unordered_map>
#include <vector>

std::unordered_map<std::string, std::vector<std::string>> adj = {
    {"A", {"B", "C"}},
    {"B", {"D"}},
    {"C", {}},
    {"D", {}},
};
adj["A"];  // {"B", "C"}
```

**Example (Adjacency List):**

```cpp
#include <unordered_map>
#include <unordered_set>
#include <vector>
#include <queue>
#include <string>

// Init with known adjacency list
std::unordered_map<std::string, std::vector<std::string>> adj = {
    {"A", {"B", "C"}},
    {"B", {"D"}},
    {"C", {}},
    {"D", {}},
};
adj["A"];  // {"B", "C"}

class Graph {
  std::unordered_map<std::string, std::vector<std::string>> adj;

public:
  void addVertex(const std::string& v) {
    adj.emplace(v, std::vector<std::string>{});
  }

  void addEdge(const std::string& from, const std::string& to, bool undirected = true) {
    addVertex(from);
    addVertex(to);
    adj[from].push_back(to);
    if (undirected) adj[to].push_back(from);
  }

  std::vector<std::string> neighbors(const std::string& v) {
    return adj.count(v) ? adj[v] : std::vector<std::string>{};
  }

  std::vector<std::string> bfs(const std::string& start) {
    std::unordered_set<std::string> visited{start};
    std::vector<std::string> order;
    std::queue<std::string> q;
    q.push(start);
    while (!q.empty()) {
      auto v = q.front(); q.pop();
      order.push_back(v);
      for (const auto& n : neighbors(v)) {
        if (!visited.count(n)) {
          visited.insert(n);
          q.push(n);
        }
      }
    }
    return order;
  }
};

Graph g;
g.addEdge("A", "B");
g.addEdge("A", "C");
g.addEdge("B", "D");
g.bfs("A");  // {"A", "B", "C", "D"}
```

**Usage:**

- Social networks / friendships
- Maps & routing
- Dependency graphs
- Recommendation systems

---

## 14. Trie (Prefix Tree)

**Definition:** A tree where each edge represents a character; paths from root spell strings. Optimized for prefix search and autocomplete.

**Init with known values:**

```cpp
// Needs Trie from the example below
Trie trie;
for (const std::string& word : {"cat", "cats", "catalogue", "car"}) {
  trie.insert(word);
}
trie.search("cat");  // true
```

**Example:**

```cpp
#include <unordered_map>
#include <vector>
#include <string>

struct TrieNode {
  std::unordered_map<char, TrieNode*> children;
  bool isEnd = false;
};

class Trie {
  TrieNode* root = new TrieNode();

public:
  void insert(const std::string& word) {
    auto* node = root;
    for (char ch : word) {
      if (!node->children.count(ch))
        node->children[ch] = new TrieNode();
      node = node->children[ch];
    }
    node->isEnd = true;
  }

  bool search(const std::string& word) {
    auto* node = root;
    for (char ch : word) {
      if (!node->children.count(ch)) return false;
      node = node->children[ch];
    }
    return node->isEnd;
  }

  bool startsWith(const std::string& prefix) {
    auto* node = root;
    for (char ch : prefix) {
      if (!node->children.count(ch)) return false;
      node = node->children[ch];
    }
    return true;
  }

  std::vector<std::string> wordsWithPrefix(const std::string& prefix) {
    auto* node = root;
    for (char ch : prefix) {
      if (!node->children.count(ch)) return {};
      node = node->children[ch];
    }
    std::vector<std::string> result;
    dfs(node, prefix, result);
    return result;
  }

  std::vector<std::string> getAllWords() {
    return wordsWithPrefix("");
  }

private:
  void dfs(TrieNode* curr, std::string path, std::vector<std::string>& result) {
    if (curr->isEnd) result.push_back(path);
    for (auto& [ch, child] : curr->children)
      dfs(child, path + ch, result);
  }
};

// Init from known words
Trie trie;
for (const std::string& word : {"cat", "cats", "catalogue", "car"}) {
  trie.insert(word);
}

trie.search("cat");              // true
trie.startsWith("cat");          // true
trie.wordsWithPrefix("cat");     // {"cat", "cats", "catalogue"}
```

**How auto-retrieve works:**

1. Walk down the Trie following the prefix (`c → a → t`)
2. From that node, DFS every branch
3. Whenever `isEnd == true`, push the built string into the result

**Usage:**

- Autocomplete / typeahead (`wordsWithPrefix`)
- Spell checkers
- IP routing / dictionary lookup
- Word games (Boggle, Scrabble)

---

## 15. Deque (Double-Ended Queue)

**Definition:** A queue that supports insert and remove at both ends in O(1). STL: `std::deque`.

**Init with known values:**

```cpp
#include <deque>

std::deque<int> dq = {1, 2, 3};
dq.front();  // 1
dq.back();   // 3
```

**Example:**

```cpp
#include <deque>

// Init with known values
std::deque<int> dq = {1, 2, 3};
dq.push_back(4);     // push back
dq.push_front(0);    // push front
dq.pop_back();       // pop back → removes 4
dq.pop_front();      // pop front → removes 0
dq.front();
dq.back();

template <typename T>
class Deque {
  std::deque<T> items;
public:
  void pushFront(const T& item) { items.push_front(item); }
  void pushBack(const T& item) { items.push_back(item); }
  void popFront() { if (!items.empty()) items.pop_front(); }
  void popBack() { if (!items.empty()) items.pop_back(); }
  T* peekFront() { return items.empty() ? nullptr : &items.front(); }
  T* peekBack() { return items.empty() ? nullptr : &items.back(); }
};
```

**Usage:**

- Sliding window maximum/minimum
- Palindrome checks
- Work-stealing schedulers
- Undo buffers with both ends

> Note: Prefer `std::deque` over `vector` for true O(1) ends (`vector` front ops are O(n)).

---

## 16. Hash Table (custom / chaining)

**Definition:** Maps keys to values via a hash function into buckets. Collisions handled by chaining or open addressing. Average O(1) ops. Prefer `std::unordered_map` in practice.

**Init with known values:**

```cpp
// Needs HashTable from the example below
HashTable<int> table;
table.set("apple", 3);
table.set("banana", 5);
table.get("apple");  // 3
```

**Example:**

```cpp
#include <vector>
#include <string>
#include <utility>
#include <optional>

template <typename V>
class HashTable {
  std::vector<std::vector<std::pair<std::string, V>>> buckets;
  size_t tableSize;

  size_t hash(const std::string& key) const {
    size_t total = 0;
    const size_t PRIME = 31;
    size_t n = std::min(key.size(), size_t(100));
    for (size_t i = 0; i < n; i++)
      total = (total * PRIME + key[i]) % tableSize;
    return total;
  }

public:
  HashTable(size_t size = 53) : buckets(size), tableSize(size) {}

  void set(const std::string& key, const V& value) {
    auto& bucket = buckets[hash(key)];
    for (auto& [k, v] : bucket) {
      if (k == key) { v = value; return; }
    }
    bucket.emplace_back(key, value);
  }

  std::optional<V> get(const std::string& key) {
    for (auto& [k, v] : buckets[hash(key)]) {
      if (k == key) return v;
    }
    return std::nullopt;
  }
};

// Init with known pairs
HashTable<int> table;
table.set("apple", 3);
table.set("banana", 5);
table.get("apple");  // 3
```

**Usage:**

- Implementing map/set internals
- Caching layers
- Symbol tables in compilers
- Fast associative lookups

---

## Summary Table

| Data Structure        | Ordered?     | Duplicates? | Avg Access | Avg Insert | Avg Delete | Best For                       | C++ Built-in / STL       |
| --------------------- | ------------ | ----------- | ---------- | ---------- | ---------- | ------------------------------ | ------------------------ |
| Array / vector        | Yes          | Yes         | O(1)       | O(n)\*     | O(n)\*     | Indexed lists, iteration       | `vector` / `array`       |
| String                | Yes          | Yes (chars) | O(1) char  | O(n)†      | O(n)†      | Text, parsing, prefix/suffix   | `string`                 |
| Stack                 | Yes          | Yes         | O(1) top   | O(1)       | O(1)       | Undo, DFS, parsing             | `stack` / `vector`       |
| Queue                 | Yes          | Yes         | O(1) front | O(1)       | O(1)       | BFS, scheduling                | `queue` / `deque`        |
| Linked List           | Yes          | Yes         | O(n)       | O(1)\*\*\* | O(1)\*\*\* | Frequent head insert/delete    | `forward_list` / custom  |
| Doubly Linked List    | Yes          | Yes         | O(n)       | O(1)\*\*\* | O(1)\*\*\* | LRU cache, bidirectional walk  | `list` / custom          |
| Hash Map              | No           | Keys unique | O(1)       | O(1)       | O(1)       | Key–value lookup, cache        | `unordered_map`          |
| Ordered Map           | Sorted       | Keys unique | O(log n)   | O(log n)   | O(log n)   | Sorted key–value               | `map`                    |
| Hash Set              | No           | No          | O(1)       | O(1)       | O(1)       | Uniqueness, membership         | `unordered_set`          |
| Tree (N-ary)          | Hierarchical | Yes         | O(n)       | O(1) child | O(n)       | Hierarchies, FS, DOM           | custom                   |
| Binary Tree           | Hierarchical | Yes         | O(n)       | O(1) child | O(n)       | Binary hierarchies             | custom                   |
| BST                   | Sorted       | Policy      | O(log n)   | O(log n)   | O(log n)   | Sorted dynamic data            | custom / `map`/`set`     |
| Heap / Priority Queue | Partial      | Yes         | O(1) peek  | O(log n)   | O(log n)   | Priority tasks, Top-K          | `priority_queue`         |
| Graph                 | N/A          | Edges vary  | O(V+E)     | O(1) edge  | O(E)       | Networks, routing, deps        | custom                   |
| Trie                  | Prefix       | N/A         | O(L)       | O(L)       | O(L)       | Autocomplete, dictionaries     | custom                   |
| Deque                 | Yes          | Yes         | O(1) ends  | O(1) ends  | O(1) ends  | Sliding window, both-end ops   | `deque`                  |
| Hash Table            | No           | Keys unique | O(1)       | O(1)       | O(1)       | Associative arrays (low-level) | custom / `unordered_map` |

\* Vector insert/delete in the middle is O(n); `push_back` is amortized O(1).  
\*\*\* At a known node / head (not by value search).  
† Insert/delete in the middle of a string is O(n) due to shifting.  
`L` = length of the string/key.

---

## Quick Decision Guide

| Need                         | Prefer                   |
| ---------------------------- | ------------------------ |
| Fast index access            | `vector`                 |
| Text / characters            | `string`                 |
| Unique values only           | `unordered_set`          |
| Key → value lookup           | `unordered_map`          |
| Sorted keys                  | `map` / `set`            |
| Undo / reverse order         | `stack`                  |
| Process in arrival order     | `queue`                  |
| Priority-based processing    | `priority_queue`         |
| Prefix / autocomplete        | Trie                     |
| Relationships / networks     | Graph                    |
| Sorted inserts & searches    | BST / `map`              |
| Frequent insert at both ends | `deque` / `list`         |
| Cache with eviction (LRU)    | `list` + `unordered_map` |
