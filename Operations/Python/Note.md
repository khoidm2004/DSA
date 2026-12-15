# Operations in Python

A practical reference for common control-flow and iteration patterns: loops, comprehensions, and early exit.

---

## 1. `for` with `range` (index loop)

**Definition:** Counted loop over indices via `range`. Best when you need the **index**.

**Example:**

```python
nums = [10, 20, 30]

for i in range(len(nums)):
    print(i, nums[i])  # 0 10, 1 20, 2 30

# Reverse
for i in range(len(nums) - 1, -1, -1):
    print(nums[i])

# Step by 2
for i in range(0, 10, 2):
    print(i)  # 0, 2, 4, 6, 8
```

**When to use:**
- Need index + value
- Swap / two-pointer / in-place list work
- Compare with neighbors (`nums[i]`, `nums[i + 1]`)

**Notes:**
- `range(n)` → `0 .. n-1`
- `range(start, stop, step)` — `stop` is exclusive

---

## 2. `for` over iterable (for-each values)

**Definition:** Iterates **values** of any iterable (`list`, `str`, `set`, `dict`, generators, …). Default Python loop style.

**Example:**

```python
nums = [10, 20, 30]

for n in nums:
    print(n)  # 10, 20, 30

# String characters
for ch in "hi":
    print(ch)  # "h", "i"

# Set
for id_ in {1, 2, 2}:
    print(id_)  # 1, 2 (order not guaranteed for set)

# Dict — keys by default
user = {"name": "Alice", "age": 30}
for key in user:
    print(key, user[key])

for key, value in user.items():
    print(key, value)

# Need index? use enumerate
for i, n in enumerate(nums):
    print(i, n)

for i, n in enumerate(nums, start=1):
    print(i, n)  # 1-based index
```

**When to use:**
- Read every element (most common Python loop)
- Strings, lists, sets, dict items

**Notes:**
- Prefer `for x in xs` over `for i in range(len(xs))` when index is unused.
- Use `enumerate` when you need both index and value.

---

## 3. Dict key / value iteration

**Definition:** Explicit ways to walk dictionaries (keys, values, or pairs).

**Example:**

```python
scores = {"alice": 100, "bob": 90}

for key in scores.keys():      # or: for key in scores
    print(key)

for value in scores.values():
    print(value)

for key, value in scores.items():
    print(key, value)
```

**When to use:**
- Frequency maps, adjacency lists, caches
- Always prefer `.items()` when you need both key and value

---

## 4. `while`

**Definition:** Repeats while a condition is true. Condition checked **before** each iteration.

**Example:**

```python
i = 0
while i < 3:
    print(i)  # 0, 1, 2
    i += 1

# Process until empty
from collections import deque
q = deque([1, 2, 3])
while q:
    x = q.popleft()
    print(x)

# Binary search style
def binary_search(arr, target):
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if arr[mid] == target:
            return mid
        if arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

**When to use:**
- Unknown number of iterations
- Queues, stacks, binary search
- Graph BFS/DFS iterative loops

**Notes:**
- Always update state inside the body or you get an infinite loop.
- Python has **no** `do...while`; emulate with `while True` + `break`.

```python
while True:
    value = "ok"  # pretend input
    if value == "ok":
        break
```

---

## 5. `break` / `continue` / `else` on loops

**Definition:**
- `break` — exit the loop entirely
- `continue` — skip to the next iteration
- `else` on a loop — runs if the loop **did not** `break`

**Example:**

```python
for i in range(5):
    if i == 2:
        continue  # skip 2
    if i == 4:
        break     # stop before printing 4
    print(i)      # 0, 1, 3

# else: search pattern
nums = [1, 3, 5]
for n in nums:
    if n % 2 == 0:
        print("found even")
        break
else:
    print("no even found")  # runs because no break
```

**When to use:**
- Early exit when a target is found
- Skip invalid items
- `for`/`while` + `else` for “completed without finding”

---

## 6. Comprehensions (`list` / `dict` / `set` / generator)

**Definition:** Compact loops that build a new collection (or a lazy generator).

**Example:**

```python
nums = [1, 2, 3, 4, 5]

[n * 2 for n in nums]                    # [2, 4, 6, 8, 10]
[n for n in nums if n % 2 == 0]          # [2, 4]
{n * n for n in nums}                    # set of squares
{n: n * n for n in nums}                 # dict of squares

# Nested
matrix = [[1, 2], [3, 4]]
[x for row in matrix for x in row]       # [1, 2, 3, 4]

# Generator (lazy)
gen = (n * 2 for n in nums)
sum(gen)  # 30
```

**When to use:**
- Transform / filter into a new list/dict/set
- Prefer a normal `for` if the body is multi-statement or side-effect heavy

---

## 7. Built-in iteration helpers (`map` / `filter` / `zip` / `any` / `all` / `next`)

**Definition:** Functional-style helpers over iterables. Often pair with comprehensions.

**Example:**

```python
nums = [1, 2, 3, 4, 5]

list(map(lambda n: n * 2, nums))         # [2, 4, 6, 8, 10]
list(filter(lambda n: n % 2 == 0, nums)) # [2, 4]

# Prefer comprehensions in most Python code:
[n * 2 for n in nums]
[n for n in nums if n % 2 == 0]

any(n > 4 for n in nums)   # True  — short-circuit
all(n > 0 for n in nums)   # True

# zip — walk multiple sequences together
names = ["a", "b", "c"]
ages = [1, 2, 3]
for name, age in zip(names, ages):
    print(name, age)

# next — first match
next((n for n in nums if n > 3), None)  # 4
```

**When to use:**
- `any` / `all` for early boolean checks
- `zip` for parallel iteration / two pointers over two lists
- `next` for “find first”

---

## 8. Recursion (as an operation pattern)

**Definition:** A function calling itself with a smaller/closer-to-base case. Often replaces explicit stacks/loops for trees.

**Example:**

```python
def factorial(n: int) -> int:
    if n <= 1:
        return 1
    return n * factorial(n - 1)

def dfs(node, graph, visited):
    if node in visited:
        return
    visited.add(node)
    for nxt in graph.get(node, []):
        dfs(nxt, graph, visited)
```

**When to use:**
- Trees / graphs / divide-and-conquer
- Default recursion limit ~1000 → use iterative `while` + stack for deep graphs, or `sys.setrecursionlimit` carefully

---

## Summary Table

| Operation | What it iterates | Index? | Can `break`? | Best for |
|-----------|------------------|--------|--------------|----------|
| `for i in range(...)` | Indices | Yes | Yes | Indices, two pointers |
| `for x in iterable` | Values | Via `enumerate` | Yes | Default walk |
| `for k, v in d.items()` | Dict pairs | Keys | Yes | Maps / counters |
| `while` | Until condition false | Manual | Yes | Unknown length / BFS |
| `while True` + `break` | Emulate do-while | Manual | Yes | Must run once first |
| Comprehension | Iterable → new collection | Via `enumerate` | No | Transforms / filters |
| `any` / `all` / `next` | Iterable | N/A | Early exit built-in | Search / predicates |
| `map` / `filter` / `zip` | Iterables | N/A | No | Functional helpers |
| Recursion | Call stack | N/A | via return | Trees, DFS |

---

## Quick Decision Guide

| Need | Prefer |
|------|--------|
| Index + value | `enumerate` |
| Values only | `for x in xs` |
| Stop early when found | `for` + `break`, or `next` / `any` |
| Transform → new list | list comprehension |
| Aggregate to one value | `sum` / `min` / `max` / loop |
| Unknown iterations | `while` |
| Dict keys + values | `.items()` |
| Parallel lists | `zip` |
| Tree / graph walk | Recursion or `while` + stack/queue |
