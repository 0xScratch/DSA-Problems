# Sum of Distances

- **Platform**: [LeetCode](https://leetcode.com/problems/sum-of-distances/description/)
- **Other Tags**: `Array`, `Hash Table`

## 1. Approach and intuition

The key observation is that **we don't need to calculate the distance between every pair of indices containing the same value individually**.

Instead, we can group indices according to their corresponding values and calculate the total distance for each index using the sum and count of indices on its left and right sides.

This allows us to avoid nested loops and solve the problem efficiently.

### Step 1: Group indices according to their values

We create two hash maps:

```cpp
unordered_map<int, vector<int>> mp;
unordered_map<int, long long> total;
```

Their purposes are different:

- `mp`: Stores all the indices where a particular number occurs.
- `total`: Stores the sum of all indices where a particular number occurs.

For example, consider:

`nums = [1, 3, 1, 1, 2]`

After processing the array, the maps conceptually contain:

**Index grouping (`mp`):**

```text
1 -> [0, 2, 3]
3 -> [1]
2 -> [4]
```

**Sum of indices (`total`):**

```text
1 -> 5       (0 + 2 + 3)
3 -> 1
2 -> 4
```

Why do we need these two maps?

The index grouping allows us to process only indices containing the same value together.

The total sum of indices allows us to calculate the contribution from the right side without traversing those indices again.

We populate both maps in a single traversal:

```cpp
for (int i = 0; i < nums.size(); i++) {
    mp[nums[i]].push_back(i);
    total[nums[i]] += i;
}
```

Notice that we store the indices in increasing order because we traverse the original array from left to right.

This ordering becomes important in the next step.

### Step 2: Separate the contribution into left and right sides

Suppose a particular number occurs at these positions:

`positions = [0, 2, 3, 7, 9]`

Let's say we want to calculate the answer for index `3`.

The required distance is the sum of the distances to every other occurrence of the same number.

We can divide these occurrences into two groups:

1. Indices to the left of the current index.
2. Indices to the right of the current index.

For the current index `3`:

- Left indices: `[0, 2]`
- Right indices: `[7, 9]`

Therefore:

`Answer = Left contribution + Right contribution`

The important observation is that we can calculate both contributions using multiplication and addition instead of individually calculating every distance.

### Step 3: Calculate the left contribution

Let's define:

- `current` = Current index.
- `j` = Number of occurrences before the current index.
- `leftSum` = Sum of all indices before the current index.

Every index on the left is smaller than `current`.

Therefore, the distance from a left index `p` to `current` is:

`current - p`

Since there are `j` indices on the left:

`Left contribution = (current - p1) + (current - p2) + ... + (current - pj)`

Expanding:

`= j * current - (p1 + p2 + ... + pj)`

Since the sum of all left indices is stored in `leftSum`:

**Left contribution = `j * current - leftSum`**

This is the first important formula.

We don't need to individually calculate the distance to every left index.

We only need their count and sum.

### Step 4: Calculate the right contribution

Now let's calculate the contribution from indices on the right.

We define:

- `totalCount` = Total number of occurrences of the current number.
- `rightCount` = Number of occurrences after the current index.
- `totalSum` = Sum of all indices containing the current number.
- `rightSum` = Sum of all indices after the current index.

Since we already know the total sum of indices, we can calculate the right-side sum by subtracting the left-side sum and the current index:

`rightSum = totalSum - leftSum - current`

Similarly, the number of indices on the right is:

`rightCount = totalCount - j - 1`

Why subtract `j + 1`?

- `j` represents the number of indices before the current index.
- `1` represents the current index itself.

Therefore, the remaining indices must be on the right.

Now, every right-side index is greater than `current`.

The distance from a right index `p` to `current` is:

`p - current`

Adding these distances:

`Right contribution = (p1 - current) + (p2 - current) + ...`

Expanding:

`= (p1 + p2 + ...) - (rightCount * current)`

Therefore:

**Right contribution = `rightSum - rightCount * current`**

This is the second important formula.

### Step 5: Combine both contributions

Now we have:

`Left contribution = j * current - leftSum`

`Right contribution = rightSum - rightCount * current`

Therefore:

`Answer = (j * current - leftSum) + (rightSum - rightCount * current)`

This is exactly the formula used in our implementation.

```cpp
long long ans = (j * current - leftSum)
              + (rightSum - rightCount * current);
```

After calculating the answer for the current index, we update `leftSum`:

```cpp
leftSum += current;
```

Why?

Because the current index will become part of the left side when we move to the next occurrence.

This allows us to maintain the left-side sum incrementally without recalculating it.

### Step 6: Process every group independently

Once we have grouped the indices, we iterate through every value and process its corresponding positions.

```cpp
for (auto& [num, positions] : mp)
```

If a number occurs only once, there are no other matching indices.

Therefore, its answer is already `0`, which is the initial value in our result array.

We can skip such groups:

```cpp
if (positions.size() > 1)
```

For every remaining group, we initialize:

```cpp
long long leftSum = 0;
long long rightSum = 0;
long long rightCount = 0;

long long totalSum = total[num];
long long totalCount = positions.size();
```

Then we traverse the group's positions and calculate the answer for each index using the formulas derived above.

The important point is that **we process every occurrence exactly once**, and each occurrence requires only constant-time calculations.

This eliminates the need for nested comparisons between equal elements.

## 2. Optimized C++ solution

```cpp
class Solution {
public:
    vector<long long> distance(vector<int>& nums) {
        vector<long long> result(nums.size(), 0);

        unordered_map<int, long long> total;
        unordered_map<int, vector<int>> mp;

        // Group indices and calculate the total index sum.
        for (int i = 0; i < nums.size(); i++) {
            mp[nums[i]].push_back(i);
            total[nums[i]] += i;
        }

        // Process each group of equal numbers.
        for (auto& [num, positions] : mp) {
            if (positions.size() > 1) {
                long long leftSum = 0;
                long long rightSum = 0;
                long long rightCount = 0;

                long long totalSum = total[num];
                long long totalCount = positions.size();

                for (int j = 0; j < totalCount; j++) {
                    long long current = positions[j];

                    rightCount = totalCount - j - 1;
                    rightSum = totalSum - leftSum - current;

                    long long ans =
                        (j * current - leftSum) +
                        (rightSum - rightCount * current);

                    result[current] = ans;

                    // Include the current index in the left side.
                    leftSum += current;
                }
            }
        }

        return result;
    }
};
```

---

## 3. Time complexity analysis

Let:

- `n` = Number of elements in the input array.
- `k` = Number of distinct values in the array.

There are two main parts to consider.

### Part 1: Building the hash maps

```cpp
for (int i = 0; i < nums.size(); i++) {
    mp[nums[i]].push_back(i);
    total[nums[i]] += i;
}
```

The loop traverses all `n` elements exactly once.

For every element, we perform:

- A hash map lookup/insertion in `mp`.
- An insertion into the corresponding index vector.
- A hash map lookup/insertion in `total`.
- An addition to the corresponding index sum.

Hash map operations take O(1) time on average.

Therefore, processing all `n` elements takes:

**Time complexity: O(n) average**

### Part 2: Processing all groups

```cpp
for (auto& [num, positions] : mp) {
    if (positions.size() > 1) {
        // ...
        for (int j = 0; j < totalCount; j++) {
            // Constant-time calculations.
        }
    }
}
```

The outer loop iterates over all `k` distinct values.

The inner loop processes the indices belonging to the current value.

Although we have nested loops, they do not result in O(n²) complexity.

Why?

Because each index belongs to exactly one group.

If the groups contain `m1`, `m2`, ..., `mk` indices, then:

`m1 + m2 + ... + mk = n`

Therefore, the combined number of inner-loop iterations across all groups is exactly `n` (excluding groups skipped because they contain only one occurrence).

Each iteration performs a constant number of arithmetic operations and assignments.

The outer loop additionally performs O(k) iterations, where `k <= n`.

Therefore:

**Time complexity: O(n + k) = O(n)**

### Overall time complexity

Combining both parts:

`O(n) + O(n)`

Therefore:

**Overall time complexity: O(n) average**

Note: Since we use `unordered_map`, this is the average-case complexity. Hash map operations can theoretically degrade in the worst case due to collisions.

---

## 4. Space complexity analysis

There are three main data structures.

### Part 1: Result array

```cpp
vector<long long> result(nums.size(), 0);
```

The result array contains `n` elements.

Therefore:

**Space complexity: O(n)**

### Part 2: Index grouping map

```cpp
unordered_map<int, vector<int>> mp;
```

Every input index is stored exactly once in one of the vectors.

Across all groups, the total number of stored indices is `n`.

Therefore:

**Space complexity: O(n)**

### Part 3: Total index sum map

```cpp
unordered_map<int, long long> total;
```

This map stores one sum for every distinct value.

If there are `k` distinct values, it stores `k` entries.

Therefore:

**Space complexity: O(k)**

Since `k <= n`:

`O(k) = O(n)`

### Other variables

Variables such as `leftSum`, `rightSum`, `rightCount`, `totalSum`, `totalCount`, and `current` occupy constant space.

### Overall auxiliary space complexity

Combining the data structures:

`O(n) + O(n) + O(k)`

Ignoring constants:

**Overall auxiliary space complexity: O(n)**

This is also O(n) even when excluding the returned result array, because the two hash maps require linear space.

---

## 5. Final complexity

| Complexity | Result |
|---|---|
| Time | O(n) average |
| Auxiliary space | O(n) |

**Key optimization:** Instead of comparing every pair of indices containing the same value, we group indices using a hash map and calculate their total distances using the count and sum of indices on the left and right. This allows us to process every index in constant time after grouping.

**Important pattern:** When calculating the sum of distances between a position and multiple positions on either side, consider using the number of positions and their cumulative sum. This transforms repeated distance calculations into simple mathematical expressions and can eliminate nested loops.
