# LeetCode Solutions Note in C++

## 1. Two Sum

- Solution 1: num2 = target - item then find if num2 in vector or not - O(n^2)
- Solution 2: similar to solution 1 but use unordered_map to store and retrieve index - O(n)

## 2. Palindrome Number

- Solution 1: Detach last digit then create reversed num = reverse num * 10 + last digit - O(log10 x)

## 3. Roman Integer

- Solution 1: if prev num < current num => result - prev num - O(n)

## 14. Longest Common Prefix

- Solution 1: Trie (Prefix tree) O(m*n) m length of word, n number of words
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
- Solution 2: Take first word as prefix then trim till find === 0 O(m*n)

## 20. Valid Parentheses
- Solution 1: Stack insert open parenthesis and compare the rest using unordered_map O(n)
