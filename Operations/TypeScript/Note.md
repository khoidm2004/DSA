# Operations in TypeScript

A practical reference for common control-flow and iteration patterns: loops, callbacks, and early exit.

---

## 1. `for` (index loop)

**Definition:** Classic counted loop with initializer, condition, and step. Best when you need the **index**.

**Example:**

```typescript
const nums = [10, 20, 30];

for (let i = 0; i < nums.length; i++) {
  console.log(i, nums[i]); // 0 10, 1 20, 2 30
}

// Reverse
for (let i = nums.length - 1; i >= 0; i--) {
  console.log(nums[i]);
}

// Step by 2
for (let i = 0; i < 10; i += 2) {
  console.log(i); // 0, 2, 4, 6, 8
}
```

**When to use:**
- Need index + value
- Swap / two-pointer / in-place array work
- Compare with neighbors (`nums[i]`, `nums[i + 1]`)

**Notes:**
- Prefer `let` for the counter (block-scoped).
- Off-by-one: use `i < length` (not `<=`) for 0-based arrays.

---

## 2. `for...of` (for-each values)

**Definition:** Iterates **values** of an iterable (`Array`, `string`, `Map`, `Set`, etc.). No index by default.

**Example:**

```typescript
const nums = [10, 20, 30];

for (const n of nums) {
  console.log(n); // 10, 20, 30
}

// String characters
for (const ch of "hi") {
  console.log(ch); // "h", "i"
}

// Set / Map
for (const id of new Set([1, 2, 2])) {
  console.log(id); // 1, 2
}

for (const [key, value] of new Map([["a", 1], ["b", 2]])) {
  console.log(key, value);
}

// Need index? use entries()
for (const [i, n] of nums.entries()) {
  console.log(i, n);
}
```

**When to use:**
- Read every element without caring about index
- Cleanest default for arrays / strings / sets

**Notes:**
- Do **not** confuse with `for...in` (see below).
- `const` in the loop is fine — each iteration gets a new binding.

---

## 3. `for...in` (keys / indices)

**Definition:** Iterates **enumerable keys** of an object (or array indices as strings). Usually avoid for arrays.

**Example:**

```typescript
const user = { name: "Alice", age: 30 };

for (const key in user) {
  console.log(key, user[key as keyof typeof user]);
}

// On arrays — indices as strings (usually prefer for...of)
const arr = [10, 20];
for (const i in arr) {
  console.log(i, arr[Number(i)]); // "0" 10, "1" 20
}
```

**When to use:**
- Plain objects where you need keys
- Prefer `Object.keys` / `Object.entries` for clearer code

**Notes:**
- For arrays, prefer `for...of` or indexed `for`.
- Can pick up inherited enumerable properties on objects.

---

## 4. `forEach` (array callback)

**Definition:** Array method that runs a callback for each element. Cannot use `break` / `continue` / `return` to exit the outer function early the same way as a loop.

**Example:**

```typescript
const nums = [10, 20, 30];

nums.forEach((n, i) => {
  console.log(i, n);
});

// Side effects only — prefer map/filter for transforms
const doubled: number[] = [];
nums.forEach((n) => doubled.push(n * 2));
```

**When to use:**
- Simple side effects (logging, pushing to another structure)
- Prefer `map` / `filter` / `reduce` when building a new value

**Notes:**
- `return` inside `forEach` only skips the rest of **that** callback — it does **not** break the loop.
- To stop early, use `for...of` + `break`, or `.some` / `.every`.

---

## 5. `while`

**Definition:** Repeats while a condition is true. Condition checked **before** each iteration.

**Example:**

```typescript
let i = 0;
while (i < 3) {
  console.log(i); // 0, 1, 2
  i++;
}

// Two pointers / process until empty
const q = [1, 2, 3];
while (q.length > 0) {
  const x = q.shift()!;
  console.log(x);
}

// Binary search style
function binarySearch(arr: number[], target: number): number {
  let lo = 0;
  let hi = arr.length - 1;
  while (lo <= hi) {
    const mid = Math.floor((lo + hi) / 2);
    if (arr[mid] === target) return mid;
    if (arr[mid] < target) lo = mid + 1;
    else hi = mid - 1;
  }
  return -1;
}
```

**When to use:**
- Unknown number of iterations
- Queues, stacks, binary search, “keep going until condition”
- Graph BFS/DFS iterative loops

**Notes:**
- Always update state inside the body or you get an infinite loop.

---

## 6. `do...while`

**Definition:** Like `while`, but the body runs **at least once**; condition checked **after**.

**Example:**

```typescript
let n = 0;
do {
  console.log(n);
  n++;
} while (n < 3); // 0, 1, 2

// Useful when you must run once before checking
let input: string;
do {
  input = "ok"; // pretend user input
} while (input !== "ok");
```

**When to use:**
- Must execute once before validating
- Rare in LeetCode; `while` is usually enough

---

## 7. `break` / `continue` / labels

**Definition:**
- `break` — exit the loop entirely
- `continue` — skip to the next iteration
- Labels — break/continue an outer loop

**Example:**

```typescript
for (let i = 0; i < 5; i++) {
  if (i === 2) continue; // skip 2
  if (i === 4) break;    // stop before printing 4
  console.log(i);        // 0, 1, 3
}

outer: for (let i = 0; i < 3; i++) {
  for (let j = 0; j < 3; j++) {
    if (i === 1 && j === 1) break outer;
    console.log(i, j);
  }
}
```

**When to use:**
- Early exit when a target is found
- Skip invalid items without nesting `if` deeply

---

## 8. Array transforms (`map` / `filter` / `reduce` / `some` / `every` / `find`)

**Definition:** Functional iteration that returns a new value (or boolean). Often clearer than manual loops for transforms.

**Example:**

```typescript
const nums = [1, 2, 3, 4, 5];

nums.map((n) => n * 2);           // [2, 4, 6, 8, 10]
nums.filter((n) => n % 2 === 0);  // [2, 4]
nums.reduce((sum, n) => sum + n, 0); // 15

nums.some((n) => n > 4);          // true  — stop early when found
nums.every((n) => n > 0);         // true
nums.find((n) => n > 3);          // 4
nums.findIndex((n) => n > 3);     // 3
```

**When to use:**
- Build new arrays / aggregates without mutating
- Early boolean checks → `some` / `every` (can short-circuit)

---

## 9. Recursion (as an operation pattern)

**Definition:** A function calling itself with a smaller/closer-to-base case. Often replaces explicit stacks/loops for trees.

**Example:**

```typescript
function factorial(n: number): number {
  if (n <= 1) return 1;      // base case
  return n * factorial(n - 1); // recursive case
}

function dfs(node: string, graph: Map<string, string[]>, visited: Set<string>) {
  if (visited.has(node)) return;
  visited.add(node);
  for (const next of graph.get(node) ?? []) {
    dfs(next, graph, visited);
  }
}
```

**When to use:**
- Trees / graphs / divide-and-conquer
- Watch stack depth on large inputs → iterative `while` + stack

---

## Summary Table

| Operation | What it iterates | Index? | Can `break`? | Best for |
|-----------|------------------|--------|--------------|----------|
| `for (;;)` | Custom range | Yes | Yes | Indices, two pointers |
| `for...of` | Iterable values | Via `.entries()` | Yes | Default array/string walk |
| `for...in` | Object keys | Keys as strings | Yes | Plain objects (careful) |
| `forEach` | Array elements | Yes (2nd arg) | No | Simple side effects |
| `while` | Until condition false | Manual | Yes | Unknown length / BFS |
| `do...while` | At least once | Manual | Yes | Must run once first |
| `map`/`filter`/`reduce` | Array | Yes in callback | No* | Transforms / aggregates |
| `some`/`every`/`find` | Array | Yes in callback | Early exit built-in | Search / predicates |
| Recursion | Call stack | N/A | via return | Trees, DFS |

\* Use `some`/`every` or a normal loop when you need early exit.

---

## Quick Decision Guide

| Need | Prefer |
|------|--------|
| Index + value | Indexed `for` or `for...of` + `.entries()` |
| Values only | `for...of` |
| Stop early when found | `for` / `for...of` + `break`, or `find` / `some` |
| Transform → new array | `map` / `filter` |
| Aggregate to one value | `reduce` (or simple `for`) |
| Unknown iterations | `while` |
| Object keys | `Object.keys` / `Object.entries` (or careful `for...in`) |
| Tree / graph walk | Recursion or `while` + stack/queue |
