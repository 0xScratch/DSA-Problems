# Count Subarrays With Median K

- **Platform**: [LeetCode](https://leetcode.com/problems/count-subarrays-with-median-k/description/)
- **Other Tags**: `Array`, `Hash Table`

## 1. Approach and intuition

The key observation is that **every valid subarray must contain `k`**, because the median of a subarray must be one of its elements.

Instead of generating all possible subarrays, we can transform the elements according to their relationship with `k`:

- If an element is greater than `k`, assign it a value of `+1`.
- If an element is smaller than `k`, assign it a value of `-1`.
- The element `k` itself contributes `0`.

### Why does this transformation work?

For `k` to be the median:

- In an even-length subarray, the number of elements greater than `k` must equal the number of elements smaller than `k`. The resulting balance is `0`. For e.g. let's say k = 4, then `[2, 4, 6]` => `[-1, 0, +1]` => `-1 + 0 + 1 = 0`.
- In an odd-length subarray, there must be exactly one more element greater than `k` than elements smaller than `k`. The resulting balance is `1`. For e.g. let's say k = 4, then `[4, 6]` => `[0, +1]` => `0 + 1 = 1`.

Therefore, a subarray containing `k` is valid if its total balance is either **0 or 1**.

### Divide the array around k

First, find the position of `k`.

Every subarray containing `k` can be formed by choosing:

1. A suffix from the left side of `k` (possibly empty).
2. `k` itself.
3. A prefix from the right side of `k` (possibly empty).

Let:

- `L` = balance of the selected left suffix.
- `R` = balance of the selected right prefix.

The subarray is valid when:

`L + R = 0` or `L + R = 1`.

Rearranging these equations:

- `L = -R`
- `L = 1 - R`

This means that for every right-side balance, we only need to find how many left-side selections have either of those two balances.

### Use a frequency table to avoid nested loops

We create a frequency array of size `2*n + 1`.

Why?

The possible balance values range from `-n` to `+n`. Since array indices cannot be negative, we use an offset of `n`:

`frequency index = balance + n`

For example:

- Balance `-1` is stored at index `n - 1`.
- Balance `0` is stored at index `n`.
- Balance `+1` is stored at index `n + 1`.

The frequency array stores the **number of left-side selections having each balance**, not the actual elements or their values.

We first record the empty left selection:

`freq[n]++`

Its balance is zero because no elements have been selected.

Next, traverse the left side backwards, calculating the balance of every possible left suffix and recording its frequency.

Then traverse the right side forwards. For each right-side balance `R`, look up:

- `freq[n - R]` — number of left selections with balance `-R`.
- `freq[n + 1 - R]` — number of left selections with balance `1 - R`.

Add both frequencies to the answer.

Before processing the right side, we also account for the case where the right selection is empty. In that case, `R = 0`, so the required left balances are `0` and `1`:

`ans = freq[n] + freq[n + 1]`

This also counts the single-element subarray `[k]`.

By using the frequency table, we avoid checking every possible left selection against every possible right selection.

## 2. Optimized C++ solution

```cpp
class Solution {
public:
    int countSubarrays(vector<int>& nums, int k) {
        int n = nums.size();

        int pos = find(nums.begin(), nums.end(), k) - nums.begin();

        vector<int> freq(2 * n + 1, 0);

        int balance = 0;

        // Record the empty left selection.
        freq[n]++;

        // Calculate and store all left-side balances.
        for (int i = pos - 1; i >= 0; i--) {
            balance += (nums[i] > k) ? 1 : -1;
            freq[balance + n]++;
        }

        int ans = 0;
        balance = 0;

        // Right side is empty.
        ans += freq[n] + freq[n + 1];

        // Calculate right-side balances and find
        // the corresponding valid left balances.
        for (int i = pos + 1; i < n; i++) {
            balance += (nums[i] > k) ? 1 : -1;

            ans += freq[n - balance];
            ans += freq[n + 1 - balance];
        }

        return ans;
    }
};
```

---

## 3. Time complexity analysis

There are three main parts to consider.

### Part 1: Finding the position of k

```cpp
int pos = find(nums.begin(), nums.end(), k) - nums.begin();
```

The `find()` operation performs a linear search.

In the worst case, it may need to traverse the entire array before finding `k`.

**Time complexity: O(n)**

### Part 2: Initializing the frequency table

```cpp
vector<int> freq(2 * n + 1, 0);
```

We create a frequency array of size `2*n + 1` and initialize all its elements to zero.

Therefore:

**Time complexity: O(2n + 1) = O(n)**

### Part 3: Traversing the left and right sides

There are two loops:

- The first loop traverses the elements to the left of `k`.
- The second loop traverses the elements to the right of `k`.

Although there are two separate loops, they collectively traverse every array element except `k`.

If the left side contains `pos` elements, the right side contains `n - pos - 1` elements.

Total iterations:

`pos + (n - pos - 1) = n - 1`

Each iteration performs a constant number of operations: updating the balance, calculating indices, and accessing the frequency array.

**Combined time complexity: O(n - 1) = O(n)**

### Overall time complexity

Combining all three parts:

`O(n) + O(2n + 1) + O(n - 1)`

Ignoring constants and lower-order terms:

**Overall time complexity: O(n)**

---

## 4. Space complexity analysis

The primary additional space used by the algorithm is the frequency array:

```cpp
vector<int> freq(2 * n + 1, 0);
```

It contains `2*n + 1` integer elements.

Therefore, its space complexity is:

**O(2n + 1) = O(n)**

Other variables, such as `n`, `pos`, `balance`, and `ans`, use constant space.

There are no additional arrays or data structures whose size grows with the input.

**Overall auxiliary space complexity: O(n)**

---

## 5. Final complexity

| Complexity | Result |
|---|---|
| Time | O(n) |
| Auxiliary space | O(n) |

**Key optimization:** Instead of using nested loops to compare every possible left selection with every possible right selection, we store left-side balance frequencies and use constant-time lookups while traversing the right side.