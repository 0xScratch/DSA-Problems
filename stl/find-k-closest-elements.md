# Find K Closest Elements

- **Platform**: [LeetCode](https://leetcode.com/problems/find-k-closest-elements/)
- **Other Tags**: `Array`, `Two Pointers`, `Binary Search`, `Sliding Window`, `Sorting`, `Heap (Priority Queue)`

## 1. Understanding the Problem

We are given:

- A sorted array `arr`.
- An integer `k`, representing how many elements we need to return.
- An integer `x`, representing the target value.

We need to select exactly `k` elements that are closest to `x`.

There are two rules for deciding which elements are closer:

1. The element with the smaller absolute difference from `x` is closer.
2. If two elements have the same absolute difference, the smaller element is considered closer.

The final result must be sorted in ascending order.

An important observation is that **the original array is already sorted**. We should try to take advantage of this rather than treating the problem as an ordinary unsorted selection problem.

---

## 2. Understanding Your Approach

Your solution uses a min-heap:

```cpp
priority_queue<int, vector<int>, greater<int>> myPq(
    arr.begin(), arr.begin() + k
);
```

Let's understand what this does.

### Step 1: Initialize the heap with the first k elements

For example:

```text
arr = [1, 2, 3, 4, 5]
k = 4
x = 3
```

You initially insert:

```text
[1, 2, 3, 4]
```

into the min-heap.

A min-heap ensures that its smallest element is always available at the top.

So:

```cpp
myPq.top() == 1
```

### Step 2: Traverse the remaining elements

Your next step is:

```cpp
for (int i = k; i < arr.size(); i++) {
    if (abs(x - myPq.top()) > abs(x - arr[i])) {
        myPq.pop();
        myPq.push(arr[i]);
    }
}
```

The intention is understandable:

- Compare the next element with an element already selected.
- If the new element is closer, remove the existing element.
- Insert the new element.

However, there is a problem.

**The top of your min-heap is the smallest selected value, not necessarily the farthest selected value from `x`.**

Let's see what happens.

Initially:

```text
Heap: [1, 2, 3, 4]
```

The top is `1`.

Now we encounter `5`.

Your comparison becomes:

```text
Distance between 1 and 3 = 2
Distance between 5 and 3 = 2
```

Since the distances are equal, your condition is false, so nothing happens.

In this particular example, the result happens to remain correct.

But consider:

```text
arr = [1, 2, 3, 4, 5]
k = 4
x = 4
```

Initially:

```text
Heap: [1, 2, 3, 4]
```

The next element is `5`.

Your comparison:

```text
Distance between 1 and 4 = 3
Distance between 5 and 4 = 1
```

Since `3 > 1`, you remove `1` and insert `5`.

That happens to be correct here.

But consider another example:

```text
arr = [1, 2, 3, 4, 5]
k = 3
x = 1
```

Initially:

```text
Heap: [1, 2, 3]
```

The next element is `4`.

Your comparison:

```text
Distance between 1 and 1 = 0
Distance between 4 and 1 = 3
```

The condition is false, so you keep the original elements.

That is correct.

Now consider:

```text
arr = [1, 2, 3, 4, 5]
k = 3
x = 5
```

Initially:

```text
Heap: [1, 2, 3]
```

The next element is `4`.

Your comparison:

```text
Distance between 1 and 5 = 4
Distance between 4 and 5 = 1
```

You remove `1` and insert `4`.

The next element is `5`.

Your heap now contains:

```text
[2, 3, 4]
```

The top is `2`.

Your comparison:

```text
Distance between 2 and 5 = 3
Distance between 5 and 5 = 0
```

You remove `2` and insert `5`.

The final selected elements are:

```text
[3, 4, 5]
```

This example works, but it does not establish that the approach is correct.

The fundamental issue is that the min-heap orders elements by their values, whereas our selection criterion is based on their distances from `x`.

For example, when `x = 3`, the elements `1` and `5` are equally far away, but the min-heap cannot tell us which selected element is farthest from `x` just by looking at its top.

### Step 3: What would be needed to fix the heap approach?

If we wanted to retain the heap approach, we would need a max-heap that prioritizes the *worst selected element*:

- Greater distance from `x` means lower priority for retention.
- If distances are equal, the larger value should be removed first.

That would allow us to compare every new element against the farthest selected element.

However, we can do better because the array is sorted.

---

## 3. Optimized Approach: Binary Search on the Window

This is the key observation:

**Because the array is sorted, the k closest elements will always form a contiguous subarray.**

Why?

Imagine that we select some elements from a sorted array.

If we select two elements at different positions, every element between them is at least as close to `x` as the more distant endpoint on the opposite side cannot always be assumed—but the important selection property is that the k closest elements can be represented by a contiguous window.

More directly, consider the distances as we move from left to right:

- For values below `x`, moving right makes the distance smaller.
- For values above `x`, moving right makes the distance larger.

So the closest elements are clustered around the position where the array crosses `x`.

We therefore don't need a heap to select individual elements.

Instead, we need to find the best starting index of a window of size `k`.

### Step 1: Define our search space

Suppose:

```text
arr = [1, 2, 3, 4, 5]
k = 3
```

All possible windows of size 3 are:

```text
[1, 2, 3]  start = 0
[2, 3, 4]  start = 1
[3, 4, 5]  start = 2
```

The starting index can only range from:

\[
0 \leq start \leq n-k
\]

We can binary search over these possible starting indices.

### Step 2: Compare the two endpoints

Suppose our current candidate window starts at `mid`.

Its elements are:

```text
arr[mid], ..., arr[mid + k - 1]
```

The two elements we need to compare are:

- The leftmost element: `arr[mid]`
- The first element immediately outside the window on the right: `arr[mid + k]`

Why these two?

Because we are deciding whether the current window should shift to the right.

If the element on the right is closer to `x` than the leftmost element, we should remove the leftmost element and include the right-side element.

The comparison is:

```cpp
if (x - arr[mid] > arr[mid + k] - x)
```

If this is true, the right-side element is closer, so we shift the window right.

Otherwise, we keep the current left boundary or search further to the left.

### Step 3: Why does this comparison also handle ties?

The problem says that when two elements are equally close, we should prefer the smaller element.

Consider:

```text
arr = [1, 2, 3, 4, 5]
x = 3
```

Suppose we compare:

```text
left element  = 2
right element = 4
```

Their distances are equal:

```text
|2 - 3| = 1
|4 - 3| = 1
```

We should prefer `2`, the smaller element.

Our condition is:

```cpp
if (x - arr[mid] > arr[mid + k] - x)
```

Because the comparison is strictly greater than, equality does not cause us to move right.

Therefore, we keep the smaller, left-side elements.

This handles the tie-breaking rule naturally.

### Step 4: Binary search

We initialize:

```cpp
int left = 0;
int right = arr.size() - k;
```

Then:

```cpp
while (left < right) {
    int mid = left + (right - left) / 2;

    if (x - arr[mid] > arr[mid + k] - x) {
        left = mid + 1;
    }
    else {
        right = mid;
    }
}
```

When the loop finishes:

```cpp
left == right
```

This index is the starting position of the optimal window.

### Step 5: Construct the answer

We simply return the `k` elements beginning at that index:

```cpp
return vector<int>(
    arr.begin() + left,
    arr.begin() + left + k
);
```

Since the original array is sorted, the returned elements are automatically sorted too.

---

## 4. Optimized C++ Solution

```cpp
class Solution {
public:
    vector<int> findClosestElements(vector<int>& arr, int k, int x) {
        int left = 0;
        int right = arr.size() - k;

        while (left < right) {
            int mid = left + (right - left) / 2;

            if (x - arr[mid] > arr[mid + k] - x) {
                left = mid + 1;
            }
            else {
                right = mid;
            }
        }

        return vector<int>(
            arr.begin() + left,
            arr.begin() + left + k
        );
    }
};
```

---

## 5. Time Complexity Analysis

Let `n` be the length of the input array.

### A. Binary search

Our search range is:

\[
0 \text{ to } n-k
\]

Each iteration cuts the search range approximately in half.

Therefore, the number of iterations is:

\[
O(\log(n-k+1))
\]

Each iteration performs only constant-time operations.

So the binary search takes:

**O(log(n-k+1))**

### B. Constructing the result

```cpp
return vector<int>(
    arr.begin() + left,
    arr.begin() + left + k
);
```

We copy exactly `k` elements into the resulting vector.

Therefore:

**O(k)**

### Overall Time Complexity

Combining both operations:

\[
O(\log(n-k+1) + k)
\]

This is commonly expressed as:

**O(log(n-k) + k)**

with the understanding that the search requires constant time when there is only one possible window.

---

## 6. Space Complexity Analysis

The binary search uses only a fixed number of variables:

```cpp
int left;
int right;
int mid;
```

Therefore, the auxiliary space used by the search is:

**O(1)**

The returned vector contains `k` elements, so it requires O(k) space.

If we count the output allocation, total space is O(k).

If we count only auxiliary space, excluding the returned output:

**O(1)**

---

## 7. Final Complexity Summary

| Complexity | Result | Explanation |
|---|---|---|
| Time | O(log(n-k+1) + k) | Binary search followed by copying k elements |
| Auxiliary Space | O(1) | Only a fixed number of variables |
| Output Space | O(k) | The resulting vector contains k elements |

### Important Takeaways

1. **Use the sorted property:** The k closest elements form a contiguous window, so we don't need to select individual elements.
2. **Binary search the window's starting index:** There are only `n-k+1` possible windows.
3. **Compare the window boundaries:** Compare `x - arr[mid]` with `arr[mid+k] - x` to decide which direction the window should move.
4. **Handle ties with a strict comparison:** Using `>` rather than `>=` keeps the smaller elements when distances are equal.
5. **Return the window directly:** Because the input is sorted, the resulting window is already in ascending order.
