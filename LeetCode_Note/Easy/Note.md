# LeetCode Solutions Note

Solutions in TypeScript, Python, and C++.

## 1. Two Sum

- Solution 1: num2 = target - item then find if num2 in the collection or not - O(n^2)

- Solution 2: similar to solution 1 but store and retrieve index - O(n)

### TypeScript

- Solution 1: scan the array for `num2` - O(n^2)

```Ts
function twoSum(nums: number[], target: number): number[] {
  for (let i = 0; i < nums.length; i++) {
    var num2 = target - nums[i];
    for (let a = 1; a < nums.length; a++) {
      if (num2 == nums[a] && a !== i) {
        return [i, a];
      }
    }
  }
  return [];
}
```

- Solution 2: use `Map` to store and retrieve index - O(n)

```Ts
function twoSum(nums: number[], target: number):number[]{
    const hashMap = new Map<number, number>();

    for (let i = 0; i < nums.length; i++){
      if (hashMap.has(target - nums[i])){
        return [hashMap.get(target - nums[i]),i];
      }
      hashMap.set(nums[i],i)
    }
};
```

### Python

- Solution 1: scan the list for `num2` - O(n^2)

```Python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        for i in range(0, len(nums), 1):
            num2 = target - nums[i]
            for a in range(1, len(nums), 1):
                if (num2 == nums[a] and a != i):
                    return [i, a]
```

- Solution 2: use `dict` to store and retrieve index - O(n)

```Python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        dict = {}
        for i in range(0, len(nums), 1):
            num2 = target - nums[i]
            if (num2 in dict):
                return [dict.get(num2), i]
            dict[nums[i]] = i
        return []
```

### C++

- Solution 1: scan the vector for `num2` - O(n^2)

```cpp
#include <vector>

class Solution {
public:
    std::vector<int> twoSum(std::vector<int>& nums, int target) {
        for (int i = 0; i < nums.size(); i++){
            int num2 = target - nums[i];
            for (int a = 0; a < nums.size(); a++){
                if(num2 == nums[a] && a != i){
                    return {i, a};
                }
            }
        }
        return {};
    }
};
```

- Solution 2: use `unordered_map` to store and retrieve index - O(n)

```cpp
#include <vector>
#include <unordered_map>

class Solution {
public:
    std::vector<int> twoSum(std::vector<int>& nums, int target) {
        std::unordered_map<int, int> hashMap;
        for (int i = 0; i < nums.size(); i++){
            int num2 = target - nums[i];
            if(hashMap.count(num2) == 1){
                auto index = hashMap.find(num2);
                return {i, index->second};
            }
            hashMap[nums[i]] = i;
        }
        return {};
    }
};

```

## 2. Palindrome Number

- Solution 1: Detach last digit then create reversed num = reverse num \* 10 + last digit - O(log10 x)

### TypeScript

- Same digit-reverse approach. Use integer division carefully (`Math.floor(x / 10)`).

```Ts
function isPalindrome(x: number): boolean {
  var test = 0;
  var temp = x;
  if (x < 0) return false;
  else if (x >= 0 && x < 10) return true;

  while (x > 0) {
    test = test * 10 + (x % 10);
    x = Math.floor(x / 10);
  }

  if (test == temp) {
    return true;
  }

  return false;
}
```

### Python

- Same digit-reverse approach. Use `x // 10` and `x % 10`.

```Python
class Solution:
    def isPalindrome(self, x: int) -> bool:
        rev = 0;
        temp = x;
        if (x<0):
            return False
        elif ( x <= 0 and x < 10):
            return True

        while (x>0):
            rev = rev*10 + (x % 10)
            x = x//10
            print(x)

        return rev == temp
```

### C++

- Same digit-reverse approach. Use `x / 10` and `x % 10`. Watch overflow if reversing into `int`.

```cpp
#include <cmath>

class Solution {
public:
    bool isPalindrome(int x) {
        if(x < 0) return false;
        else if (x >= 0 && x < 10) return true;

        long int rev = 0;
        long int temp = x;

        while (x > 0) {
            rev = rev * 10 + (x % 10);
            x = floor(x / 10);
        }

        if (rev == temp){
            return true;
        }
        return false;
    }
};
```

## 3. Roman Integer

- Solution 1: if prev num < current num => result - prev num - O(n)

### TypeScript

- Map Roman chars with a plain object or `Map`, then walk left to right.

```Ts
function romanToInt(s: string): number {
  const romanMap = new Map<string, number>([
    ["I", 1],
    ["V", 5],
    ["X", 10],
    ["L", 50],
    ["C", 100],
    ["D", 500],
    ["M", 1000],
  ]);

  var sum = 0;
  var prev = 0;
  for (let i = 0; i < s.length; i++) {
    const value = romanMap.get(s[i]);
    if (value != undefined) {
      sum += value;
      if (prev < value) {
        sum -= 2 * prev;
      }
      prev = value;
    }
  }
  return sum;
}
```

### Python

- Map Roman chars with a `dict`, then walk left to right.

```python
class Solution:
    def romanToInt(self, s: str) -> int:
        romanDict = {
            "I": 1,
            "V": 5,
            "X": 10,
            "L": 50,
            "C": 100,
            "D": 500,
            "M": 1000,
        }

        sum = 0
        prev = 0
        for i in range(0, len(s), 1):
            sum += romanDict.get(s[i])
            if prev < romanDict.get(s[i]):
                sum -= 2 * prev
            prev = romanDict.get(s[i])
        return sum
```

### C++

- Map Roman chars with `unordered_map<char, int>`, then walk left to right.

```cpp
#include <string>
#include <iostream>
#include <unordered_map>

class Solution {
public:
    int romanToInt(std::string s) {
        std::unordered_map<char, int> romanMap = {
            {'I', 1},
            {'V', 5},
            {'X', 10},
            {'L', 50},
            {'C', 100},
            {'D', 500},
            {'M', 1000},
        };
        int sum = 0;
        int prev = 0;

        for (int i = 0; i < s.size(); i++ ){
            sum += romanMap[s[i]];
            if(prev < romanMap[s[i]]){
                sum -= 2*prev;
            }
            prev = romanMap[s[i]];
        }
        return sum;
    }
};
```

## 14. Longest Common Prefix

- Solution 1: Trie (Prefix tree) O(m\*n) m length of word, n number of words
- Solution 2: Take first word as prefix then trim until the prefix matches the start of every word - O(m\*n)

### TypeScript

```ts
class TrieNode {
  children: Map<string, TrieNode> = new Map();
  isEnd = false;
}

function longestCommonPrefix(strs: string[]): string {
  const root = new TrieNode();

  for (const str of strs) {
    let node = root;
    for (const char of str) {
      let next = node.children.get(char);
      if (!next) {
        next = new TrieNode();
        node.children.set(char, next);
      }
      node = next;
    }
    node.isEnd = true;
  }

  let prefix = "";
  let node = root;
  while (node.children.size === 1 && node.isEnd !== true) {
    const [char, next] = [...node.children][0];
    prefix += char;
    node = next;
  }

  return prefix;
}
```

- Solution 2: Take first word as prefix then trim till `indexOf === 0`

### Python

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False

def longestCommonPrefix(strs: list[str]) -> str:
    root = TrieNode()

    for s in strs:
        node = root
        for ch in s:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
        node.is_end = True

    prefix = ""
    node = root
    while len(node.children) == 1 and not node.is_end:
        ch, node = next(iter(node.children.items()))
        prefix += ch

    return prefix
```

- Solution 2: Take first word as prefix then trim till `.startswith(prefix)` is true for every word

### C++

```cpp
#include <string>
#include <unordered_map>
#include <vector>

struct TrieNode {
  std::unordered_map<char, TrieNode*> children;
  bool isEnd = false;
};

std::string longestCommonPrefix(std::vector<std::string>& strs) {
  TrieNode* root = new TrieNode();

  for (const std::string& str : strs) {
    TrieNode* node = root;
    for (char ch : str) {
      if (!node->children.count(ch)) {
        node->children[ch] = new TrieNode();
      }
      node = node->children[ch];
    }
    node->isEnd = true;
  }

  std::string prefix;
  TrieNode* node = root;
  while (node->children.size() == 1 && node->isEnd != true) {
    auto it = node->children.begin();
    prefix += it->first;
    node = it->second;
  }

  return prefix;
}
```

- Solution 2: Take first word as prefix then trim till `find(prefix) == 0`

## 20. Valid Parentheses

- Solution 1: Stack insert open parenthesis and compare the rest using a map - O(n)

### TypeScript

- Use an array as stack and a `Map` (or object) from close → open.

### Python

- Use a `list` as stack and a `dict` from close → open.

### C++

- Use `stack<char>` and `unordered_map<char, char>` from close → open.
