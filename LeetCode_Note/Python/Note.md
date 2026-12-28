# LeetCode Solutions Note in Python

## 1. Two Sum

- Solution 1: num2 = target - item then find if num2 in list or not - O(n^2)
- Solution 2: similar to solution 1 but use dict to store and retrieve index - O(n)

## 2. Palindrome Number

- Solution 1: Detach last digit then create reversed num = reverse num * 10 + last digit - O(log10 x)

## 3. Roman Integer

- Solution 1: if prev num < current num => result - prev num - O(n)

## 14. Longest Common Prefix

- Solution 1: Trie (Prefix tree) O(m*n) m length of word, n number of words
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
- Solution 2: Take first word as prefix then trim till indexOf === 0 O(m*n)

## 20. Valid Parentheses
- Solution 1: Stack insert open parenthesis and compare the rest using dict O(n)
