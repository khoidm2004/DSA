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
- Solution 2: Take shortest word as prefix then trim until the prefix matches the start of every word - O(m\*n)

### TypeScript

```ts
class TrieNode {
  children = new Map<string, TrieNode>();
  isEnd = false;
}

class Trie {
  private root = new TrieNode();

  insert(str: string) {
    let current = this.root;
    for (let i = 0; i < str.length; i++) {
      if (!current.children.has(str[i])) {
        current.children.set(str[i], new TrieNode());
        current = current.children.get(str[i])!;
      } else {
        current = current.children.get(str[i])!;
      }
    }
    current.isEnd = true;
  }

  longestPrefix(): string {
    var pre = "";
    var current = this.root;
    while (!current.isEnd && current.children.size == 1) {
      for (const [char, child] of current.children) {
        pre += char;
        current = child;
      }
    }
    return pre;
  }
}

function longestCommonPrefix(strs: string[]): string {
  const trie = new Trie();
  for (let i = 0; i < strs.length; i++) {
    trie.insert(strs[i]);
  }

  var prefix = trie.longestPrefix();
  return prefix;
}
```

- Solution 2: Take shortest word as prefix then trim then check with `startsWith`

```ts
function longestCommonPrefix(strs: string[]): string {
  var shortest = strs.reduce((min, curr) =>
    curr.length < min.length ? curr : min,
  );

  var prefix = shortest;
  for (let word of strs) {
    while (!word.startsWith(prefix)) {
      prefix = prefix.slice(0, prefix.length - 1);
    }
  }
  return prefix;
}
```

### Python

- Solution 1: Prefix Tree

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.isEnd = False


class Trie:
    def __init__(self):
        self._root = TrieNode()

    def insert(self, string: str) -> None:
        current = self._root
        for i in string:
            if i not in current.children:
                current.children[i] = TrieNode()
                current = current.children.get(i)
            else:
                current = current.children.get(i)
        current.isEnd = True

    def longestPre(self) -> str:
        current = self._root
        pre = ""
        while len(current.children) == 1 and current.isEnd == False:
            for char, node in current.children.items():
                pre += char
                current = node
        return pre


class Solution:
    def __init__(self):
        self._trie = Trie()

    def longestCommonPrefix(self, strs: list[str]) -> str:
        for i in strs:
            if i == "":
                return ""
            else:
                self._trie.insert(i)

        prefix = self._trie.longestPre()
        return prefix
```

- Solution 2: Take first word as prefix then trim till `.startswith(prefix)` is true for every word

```python
class Solution:
    def longestCommonPrefix(self, strs: list[str]) -> str:
        shortest = min(strs, key=len)
        prefix = shortest
        for i in strs:
            while not i.startswith(prefix):
                prefix = prefix[:-1]
        return prefix
```

### C++

```cpp
#include <string>
#include <unordered_map>
#include <vector>

class TrieNode {
public:
  std::unordered_map<char, TrieNode *> children;
  bool isEnd = false;
};

class Trie {
private:
  TrieNode *root = new TrieNode();

public:
  void insert(std::string word) {
    TrieNode *current = root;
    for (int i = 0; i < word.size(); i++) {
      char ch = word[i];
      if (current->children.count(ch) == 0) {
        current->children[ch] = new TrieNode();
      }
      current = current->children[ch];
    }
    current->isEnd = true;
  };

  std::string longestPre() {
    TrieNode *current = root;
    std::string pre = "";
    while (current->children.size() == 1 && current->isEnd == false) {
      for (const auto &[ch, node] : current->children) {
        pre += ch;
        current = node;
      }
    }
    return pre;
  }
};

class Solution {
private:
  Trie *trie = new Trie();

public:
  std::string longestCommonPrefix(std::vector<std::string> &strs) {
    std::string prefix = "";
    for (int i = 0; i < strs.size(); i++) {
      if (strs[i].size() == 0) {
        return "";
      }
      trie->insert(strs[i]);
    }
    prefix = trie->longestPre();
    return prefix;
  }
};
```

- Solution 2: Take first word as prefix then trim till `find(prefix) == 0`

```cpp
#include <iostream>
#include <string>
#include <vector>

class Solution {

public:
  std::string longestCommonPrefix(std::vector<std::string> &strs) {
    std::string prefix = strs[0];

    for (int i = 0; i < strs.size(); i++) {
      while (strs[i].find(prefix) != 0) {
        prefix = prefix.substr(0, prefix.size() - 1);
      }
    }

    return prefix;
  }
};
```

## 20. Valid Parentheses

- Solution 1: Stack insert open parenthesis and compare the rest using a map - O(n)

### TypeScript

- Use an array as stack and a `Map` (or object) from close → open.

```ts
function isValid(s: string): boolean {
  if (s.startsWith("}") || s.startsWith(")") || s.startsWith("]")) {
    return false;
  }

  const stack: string[] = [];
  const pairs = new Map<string, string>([
    ["(", ")"],
    ["[", "]"],
    ["{", "}"],
  ]);

  for (let char of s) {
    if (char === "{" || char === "(" || char === "[") {
      stack.push(char);
    } else {
      var lastChar = stack.at(-1);
      if (lastChar !== undefined && pairs.get(lastChar) === char) {
        stack.pop();
      } else {
        stack.push(char);
      }
    }
  }
  return stack.length === 0;
}
```

### Python

- Use a `list` as stack and a `dict` from close → open.

```python
class Solution:
    def isValid(self, s: str) -> bool:
        if s.startswith(")") or s.startswith("}") or s.startswith("]"):
            return False

        pairs: dict[str] = {"(": ")", "[": "]", "{": "}"}
        stack: list[str] = []

        for char in s:
            if char == "(" or char == "{" or char == "[":
                stack.append(char)
            else:
                if len(stack) == 0:
                    stack.append(char)
                lastChar: str = stack[-1]
                if char == pairs.get(lastChar):
                    stack.pop()
                else:
                    stack.append(char)

        return len(stack) == 0
```

### C++

- Use `stack<char>` and `unordered_map<char, char>` from close → open.

```cpp
#include <stack>
#include <string>
#include <unordered_map>

class Solution {
public:
  bool isValid(std::string s) {
    if (s.find("}") == 0 || s.find("]") == 0 || s.find(")") == 0) {
      return false;
    }

    std::unordered_map<char, char> pairs = {
        {'(', ')'},
        {'[', ']'},
        {'{', '}'},
    };

    std::stack<char> stack;

    for (char ch : s) {
      if (ch == '{' || ch == '[' || ch == '(') {
        stack.push(ch);
      } else {
        if (stack.empty()) {
          stack.push(ch);
        } else {
          char lastChar = stack.top();
          if (pairs[lastChar] == ch) {
            stack.pop();
          } else {
            stack.push(ch);
          }
        }
      }
    };

    return stack.empty();
  }
};
```
