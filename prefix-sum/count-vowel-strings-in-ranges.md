# Count Vowel Strings in Ranges

- **Platform**: [LeetCode](https://leetcode.com/problems/count-vowel-strings-in-ranges/description/)
- **Other Tags**: `Array`, `String`

## 1. Approach and intuition

The key observation is that **we have multiple range queries asking for the number of strings satisfying a particular condition within a given interval**.

If we process every query by traversing the corresponding range of `words`, we may end up repeatedly checking the same strings.

Instead, we can use the **Prefix Sum** technique to preprocess the array and answer every query in constant time.

### Step 1: Identify whether a word is valid

A word is valid if:

- Its first character is a vowel.
- Its last character is also a vowel.

The vowels are `'a'`, `'e'`, `'i'`, `'o'`, and `'u'`.

We use a helper function to check whether a character is a vowel:

```cpp
bool isVowel(char c) {
    return c == 'a' || c == 'e' || c == 'i' ||
           c == 'o' || c == 'u';
}
```

For every word, we check its first and last characters using:

```cpp
isVowel(words[i].front()) && isVowel(words[i].back())
```

If both conditions are satisfied, the word contributes `1`; otherwise, it contributes `0`.

### Step 2: Build the prefix sum array

We create a prefix sum array of size `n + 1`, where `n` is the number of words.

```cpp
vector<int> p_sum(words_len + 1, 0);
```

Why do we use a size of `n + 1` instead of `n`?

The extra element allows us to represent the prefix sum before processing any words.

We define:

`p_sum[i] = Number of valid words in the range [0, i-1]`

In other words, `p_sum[i]` stores the number of valid words among the first `i` elements.

For example, consider:

`words = ["aba", "bcb", "ece", "aa", "e"]`

Their validity can be represented as:

`[1, 0, 1, 1, 1]`

The corresponding prefix sum array becomes:

`p_sum = [0, 1, 1, 2, 3, 4]`

Notice that:

- `p_sum[0] = 0`: No words have been processed.
- `p_sum[1] = 1`: One valid word among the first word.
- `p_sum[2] = 1`: One valid word among the first two words.
- `p_sum[3] = 2`: Two valid words among the first three words.
- `p_sum[5] = 4`: Four valid words in the entire array.

### Why does the prefix array have n + 1 elements?

The extra element at index `0` represents an empty prefix.

This eliminates the need for special handling when a query starts at index `0`.

Without the extra element, calculating a range beginning at index `0` would require a separate condition because there would be no prefix sum representing the elements before index `0`.

With the extra element, every query can use the same formula.

### Step 3: Calculate the prefix sums

We traverse the words array and build the prefix sum array.

```cpp
for (int i = 0; i < words_len; i++) {
    p_sum[i + 1] = p_sum[i];

    if (isVowel(words[i].front()) &&
        isVowel(words[i].back())) {
        p_sum[i + 1]++;
    }
}
```

First, we copy the previous prefix sum:

`p_sum[i + 1] = p_sum[i]`

This ensures that the current prefix sum initially carries forward the count of valid words encountered so far.

Then, if the current word satisfies the vowel condition, we increment it by `1`.

Therefore:

`p_sum[i + 1] = p_sum[i] + (isValid(words[i]) ? 1 : 0)`

After this preprocessing, we have the number of valid words in every prefix of the array.

### Step 4: Answer each query using prefix sums

Each query provides two indices:

`[start, end]`

We need to count the valid words in the inclusive range `[start, end]`.

Using our prefix sum definition:

- `p_sum[end + 1]` contains the number of valid words from index `0` through `end`.
- `p_sum[start]` contains the number of valid words from index `0` through `start - 1`.

Therefore, subtracting these two values removes everything before the starting index.

The formula becomes:

`Answer = p_sum[end + 1] - p_sum[start]`

For example, consider the query:

`[1, 4]`

Using the prefix sum array:

`p_sum = [0, 1, 1, 2, 3, 4]`

We calculate:

`p_sum[5] - p_sum[1]`

`= 4 - 1`

`= 3`

Therefore, there are three valid words in the range `[1, 4]`.

We can answer every query in O(1) time using this formula.

### Why is this approach efficient?

Without prefix sums, we would have to traverse the requested range for every query.

In the worst case, a query could cover almost the entire array, resulting in O(n) work per query.

With prefix sums:

1. We preprocess the entire words array once.
2. We answer each query using just two array accesses and one subtraction.

This avoids repeatedly checking the same words across different queries.

## 2. Optimized C++ solution

```cpp
class Solution {
public:
    vector<int> vowelStrings(vector<string>& words, vector<vector<int>>& queries) {
        int words_len = words.size();
        vector<int> p_sum(words_len + 1, 0);

        // Build the prefix sum array.
        for (int i = 0; i < words_len; i++) {
            p_sum[i + 1] = p_sum[i];

            if (isVowel(words[i].front()) &&
                isVowel(words[i].back())) {
                p_sum[i + 1]++;
            }
        }

        vector<int> ans;
        ans.reserve(queries.size());

        // Answer each query using prefix sums.
        for (auto& q : queries) {
            int start = q[0];
            int end = q[1];

            ans.push_back(p_sum[end + 1] - p_sum[start]);
        }

        return ans;
    }

    bool isVowel(char c) {
        return c == 'a' || c == 'e' || c == 'i' ||
               c == 'o' || c == 'u';
    }
};
```

---

## 3. Time complexity analysis

Let:

- `n` = Number of words.
- `q` = Number of queries.

There are two main parts to consider.

### Part 1: Building the prefix sum array

```cpp
for (int i = 0; i < words_len; i++) {
    p_sum[i + 1] = p_sum[i];

    if (isVowel(words[i].front()) &&
        isVowel(words[i].back())) {
        p_sum[i + 1]++;
    }
}
```

The loop traverses all `n` words exactly once.

For each word, we perform:

- Accessing its first and last characters using `front()` and `back()`.
- Checking whether both characters are vowels.
- Copying the previous prefix sum.
- Incrementing the prefix sum if the word is valid.

All these operations take constant time, O(1).

Also, `front()` and `back()` provide constant-time access to the first and last characters of a string.

Therefore:

**Time complexity: O(n)**

### Part 2: Processing the queries

```cpp
for (auto& q : queries) {
    int start = q[0];
    int end = q[1];

    ans.push_back(p_sum[end + 1] - p_sum[start]);
}
```

The loop processes all `q` queries.

For each query, we perform:

- Two array accesses.
- One subtraction.
- One insertion into the answer vector.

Each query takes constant time, O(1), assuming the amortized constant-time behavior of `push_back()`.

Therefore:

**Time complexity: O(q)**

### Overall time complexity

Combining both parts:

`O(n) + O(q)`

Therefore:

**Overall time complexity: O(n + q)**

Since both `n` and `q` can be as large as `10^5`, processing each query independently without preprocessing could be significantly slower.

The prefix sum approach allows us to handle all queries efficiently.

---

## 4. Space complexity analysis

There are two main additional data structures.

### Part 1: Prefix sum array

```cpp
vector<int> p_sum(words_len + 1, 0);
```

We create a prefix sum array containing `n + 1` integer elements.

Therefore:

**Space complexity: O(n)**

### Part 2: Answer vector

```cpp
vector<int> ans;
ans.reserve(queries.size());
```

The answer vector stores one integer for every query.

Since there are `q` queries, it stores `q` integers.

Therefore:

**Space complexity: O(q)**

### Other variables

Variables such as `words_len`, `start`, and `end` occupy constant space.

The helper function `isVowel()` also uses constant auxiliary space.

### Overall auxiliary space complexity

Combining the two data structures:

`O(n) + O(q)`

Therefore:

**Overall auxiliary space complexity: O(n + q)**

The input arrays `words` and `queries` are not counted as auxiliary space because they are provided as input.

---

## 5. Final complexity

| Complexity | Result |
|---|---|
| Time | O(n + q) |
| Auxiliary space | O(n + q) |

**Key optimization:** Instead of checking every word separately for every query, we preprocess the words array using prefix sums. Each prefix sum stores the number of valid vowel strings encountered so far. We can then answer any inclusive range query using `p_sum[end + 1] - p_sum[start]` in constant time.

**Important pattern:** Whenever multiple queries ask for the sum or count of elements satisfying a condition within different ranges of an array, consider converting the elements into `0` and `1` values and using prefix sums to answer each query in O(1) time after O(n) preprocessing.
