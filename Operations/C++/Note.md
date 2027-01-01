# Operations in C++

A practical reference for common control-flow, iteration patterns, and string operations: loops, range-for, algorithms, early exit, and prefix checks.

---

## 1. Classic `for` (index loop)

**Definition:** Counted loop with initializer, condition, and step. Best when you need the **index**.

**Example:**

```cpp
#include <vector>
#include <iostream>

std::vector<int> nums = {10, 20, 30};

for (size_t i = 0; i < nums.size(); i++) {
  std::cout << i << " " << nums[i] << "\n"; // 0 10, 1 20, 2 30
}

// Reverse
for (int i = (int)nums.size() - 1; i >= 0; i--) {
  std::cout << nums[i] << "\n";
}

// Step by 2
for (int i = 0; i < 10; i += 2) {
  std::cout << i << "\n"; // 0, 2, 4, 6, 8
}
```

**When to use:**
- Need index + value
- Swap / two-pointer / in-place array work
- Compare with neighbors (`nums[i]`, `nums[i + 1]`)

**Notes:**
- Prefer `size_t` for indices into `.size()`, or `int` when doing reverse counts carefully.
- Off-by-one: use `i < size()` (not `<=`) for 0-based containers.

---

## 2. Range-based `for` (for-each values)

**Definition:** Iterates **elements** of a container / array / initializer list. C++11+ equivalent of for-each.

**Example:**

```cpp
#include <vector>
#include <string>
#include <unordered_map>
#include <iostream>

std::vector<int> nums = {10, 20, 30};

for (int n : nums) {
  std::cout << n << "\n"; // 10, 20, 30
}

// Prefer const ref for non-trivial types
std::vector<std::string> words = {"a", "bb"};
for (const std::string& w : words) {
  std::cout << w << "\n";
}

// Mutate in place — use non-const reference
for (int& n : nums) {
  n *= 2;
}

// string characters
for (char ch : std::string("hi")) {
  std::cout << ch << "\n";
}

// map / unordered_map — structured bindings (C++17)
std::unordered_map<std::string, int> scores = {{"a", 1}, {"b", 2}};
for (const auto& [key, value] : scores) {
  std::cout << key << " " << value << "\n";
}

// Need index? keep a counter or use classic for
size_t i = 0;
for (int n : nums) {
  std::cout << i++ << " " << n << "\n";
}
```

**When to use:**
- Read/mutate every element without caring about index
- Cleanest default for `vector`, `string`, maps, sets

**Notes:**
- Use `const auto&` to avoid copies.
- Use `auto&` when you need to modify elements.
- Use `auto&&` for generic / forwarding cases (advanced).

---

## 3. Iterator `for` (STL style)

**Definition:** Loop with begin/end iterators — the classic STL pattern, still useful for erase/insert while iterating.

**Example:**

```cpp
#include <vector>
#include <iostream>

std::vector<int> nums = {10, 20, 30};

for (auto it = nums.begin(); it != nums.end(); ++it) {
  std::cout << *it << "\n";
}

// Erase while iterating
for (auto it = nums.begin(); it != nums.end(); ) {
  if (*it == 20) it = nums.erase(it);
  else ++it;
}
```

**When to use:**
- Erase/insert during traversal
- Algorithms that take iterator pairs
- Custom containers exposing iterators

---

## 4. `while`

**Definition:** Repeats while a condition is true. Condition checked **before** each iteration.

**Example:**

```cpp
#include <queue>
#include <vector>

int i = 0;
while (i < 3) {
  // 0, 1, 2
  i++;
}

// Process until empty
std::queue<int> q;
q.push(1); q.push(2); q.push(3);
while (!q.empty()) {
  int x = q.front();
  q.pop();
  // use x
}

// Binary search style
int binarySearch(const std::vector<int>& arr, int target) {
  int lo = 0, hi = (int)arr.size() - 1;
  while (lo <= hi) {
    int mid = lo + (hi - lo) / 2;
    if (arr[mid] == target) return mid;
    if (arr[mid] < target) lo = mid + 1;
    else hi = mid - 1;
  }
  return -1;
}
```

**When to use:**
- Unknown number of iterations
- Queues, stacks, binary search
- Graph BFS/DFS iterative loops

**Notes:**
- Always update state inside the body or you get an infinite loop.

---

## 5. `do...while`

**Definition:** Like `while`, but the body runs **at least once**; condition checked **after**.

**Example:**

```cpp
int n = 0;
do {
  // 0, 1, 2
  n++;
} while (n < 3);

// Useful when you must run once before checking
int input;
do {
  input = 1; // pretend user input
} while (input != 1);
```

**When to use:**
- Must execute once before validating
- Less common in contest/LeetCode code; `while` is usually enough

---

## 6. `break` / `continue`

**Definition:**
- `break` — exit the innermost loop/switch
- `continue` — skip to the next iteration of the innermost loop

**Example:**

```cpp
for (int i = 0; i < 5; i++) {
  if (i == 2) continue; // skip 2
  if (i == 4) break;    // stop before using 4
  // uses 0, 1, 3
}

// Nested: break only exits inner loop
for (int i = 0; i < 3; i++) {
  for (int j = 0; j < 3; j++) {
    if (i == 1 && j == 1) break; // only breaks j-loop
  }
}

// Exit both loops with a flag (or goto / return from function)
bool done = false;
for (int i = 0; i < 3 && !done; i++) {
  for (int j = 0; j < 3; j++) {
    if (i == 1 && j == 1) { done = true; break; }
  }
}
```

**When to use:**
- Early exit when a target is found
- Skip invalid items without deep nesting

**Notes:**
- C++ has no labeled `break` like JS; use flags, `return`, or restructure.

---

## 7. `<algorithm>` helpers (`for_each`, `transform`, `find_if`, `any_of`, …)

**Definition:** STL algorithms over iterator ranges. Often clearer than hand-written loops for search/transform.

**Example:**

```cpp
#include <algorithm>
#include <vector>
#include <numeric>

std::vector<int> nums = {1, 2, 3, 4, 5};

std::for_each(nums.begin(), nums.end(), [](int n) {
  // side effect per element
});

std::vector<int> doubled(nums.size());
std::transform(nums.begin(), nums.end(), doubled.begin(),
               [](int n) { return n * 2; });

auto it = std::find_if(nums.begin(), nums.end(), [](int n) {
  return n > 3;
}); // points to 4

bool any = std::any_of(nums.begin(), nums.end(), [](int n) { return n > 4; });
bool all = std::all_of(nums.begin(), nums.end(), [](int n) { return n > 0; });

int sum = std::accumulate(nums.begin(), nums.end(), 0);
```

**When to use:**
- Search / predicates → `find_if`, `any_of`, `all_of`
- Transform into another container → `transform`
- Aggregates → `accumulate`

**Notes:**
- Lambdas keep algorithm calls readable.
- For simple cases, a range-`for` is often clearer than `for_each`.

---

## 8. Recursion (as an operation pattern)

**Definition:** A function calling itself with a smaller/closer-to-base case. Often replaces explicit stacks/loops for trees.

**Example:**

```cpp
#include <unordered_map>
#include <unordered_set>
#include <vector>
#include <string>

int factorial(int n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1);
}

void dfs(const std::string& node,
         std::unordered_map<std::string, std::vector<std::string>>& graph,
         std::unordered_set<std::string>& visited) {
  if (visited.count(node)) return;
  visited.insert(node);
  for (const auto& next : graph[node]) {
    dfs(next, graph, visited);
  }
}
```

**When to use:**
- Trees / graphs / divide-and-conquer
- Deep recursion can overflow the call stack → iterative `while` + `stack`

---

## 9. String operations

**Definition:** Common string checks and transforms for LeetCode: prefix/suffix, search, slice, and rebuild. C++ uses `std::string`. This project compiles with `-std=c++17`.

**Example:**

```cpp
#include <algorithm>
#include <cctype>
#include <string>

std::string s = "([])";
std::string word = "flower";
std::string prefix = "flow";

// Prefix / suffix in C++17 — these check the whole string
word.find(prefix) == 0;  // true — starts with prefix
s.find("(") == 0;        // true
s.find(")") == 0 || s.find("}") == 0 || s.find("]") == 0;  // false
word.size() >= 2 && word.rfind("er") == word.size() - 2;    // true — ends with "er"
s.size() >= 1 && s.back() == ')';                          // true

// C++20 also has:
// word.starts_with(prefix);
// word.ends_with("er");

// Inside a loop, check the current character
for (char ch : s) {
  ch == '(';  // true only for this character
  // s.find("(") == 0 stays true for the whole string
}

// Search
word.find("low");                          // 1
word.rfind("w");                           // 3
word.find("low") != std::string::npos;     // true

// Length / index / slice
word.size();                               // 6
word[0];                                   // 'f'
word.substr(1, 3);                         // "low"
word.substr(0, 4);                         // "flow"
word.back();                               // 'r'
std::string reversed = word;
std::reverse(reversed.begin(), reversed.end());  // "rewolf"

// Mutate / rebuild
std::string t = word;
t[0] = 'F';                                // "Flower"
t += "!";
t.push_back('!');

// Char codes and conversion
static_cast<int>('A');                     // 65
static_cast<char>(65);                     // 'A'
std::stoi("42");                           // 42
std::to_string(42);                        // "42"

// Digits / letters — cast to unsigned char first
std::isdigit(static_cast<unsigned char>('7'));  // true
std::isalpha(static_cast<unsigned char>('a'));  // true

// Drop the last character (longest common prefix style)
prefix.pop_back();                         // "flo"
// or: prefix = prefix.substr(0, prefix.size() - 1);
```

**When to use:**
- Prefix / suffix checks (`find(...) == 0`, or C++20 `starts_with` / `ends_with`)
- Valid parentheses, palindrome, anagram, substring search
- Trim one trailing character while a prefix no longer matches

**Notes:**
- `find(prefix) == 0` looks at the whole string `s`. Inside `for (char ch : s)`, compare `ch` when you mean the current character.
- `s[i]` is a `char`. Use single quotes: `ch == '('`.
- `find` returns `std::string::npos` when the substring is missing.
- `std::string` is mutable: `s[0] = 'x'`, `s += ch`, and `s.pop_back()` change the same string.
- Prefer `+=` while building in a loop. `reserve` avoids repeated reallocations.

---

## Summary Table

| Operation | What it iterates | Index? | Can `break`? | Best for |
|-----------|------------------|--------|--------------|----------|
| Classic `for` | Custom range | Yes | Yes | Indices, two pointers |
| Range-based `for` | Container elements | Manual counter | Yes | Default container walk |
| Iterator `for` | `[begin, end)` | Via distance | Yes | Erase while iterating |
| `while` | Until condition false | Manual | Yes | Unknown length / BFS |
| `do...while` | At least once | Manual | Yes | Must run once first |
| `std::for_each` / `transform` | Iterator range | Manual | No* | Side effects / transforms |
| `any_of` / `all_of` / `find_if` | Iterator range | N/A | Early exit built-in | Search / predicates |
| Recursion | Call stack | N/A | via return | Trees, DFS |
| String ops | Characters / substrings | `s[i]` | N/A | Prefix, search, slice |

\* Prefer a normal loop or `find_if`/`any_of` when you need early exit.

---

## Quick Decision Guide

| Need | Prefer |
|------|--------|
| Index + value | Classic indexed `for` |
| Values only | Range-based `for` (`const auto&`) |
| Mutate elements | Range-based `for` (`auto&`) |
| Stop early when found | `for`/`while` + `break`, or `find_if` / `any_of` |
| Transform → new container | `transform` or loop + `push_back` |
| Aggregate to one value | `accumulate` or simple `for` |
| Unknown iterations | `while` |
| Erase during walk | Iterator `for` + `erase` return |
| Map keys + values | Range-`for` + structured bindings |
| Tree / graph walk | Recursion or `while` + stack/queue |
| Whole string starts with prefix | C++17: `s.find(pre) == 0` · C++20: `s.starts_with(pre)` |
| Current character is `(` | `ch == '('` |
| Substring / drop last char | `s.substr(pos, len)` / `s.pop_back()` |
