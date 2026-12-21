# Smallest Range Covering Elements from K Lists

- **Platform**: [LeetCode](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/description/)
- **Other Tags**: `Array`, `Hash Table`, `Greedy`, `Sliding Window`, `Sorting`, `Heap (Priority Queue)`

## 1. Approach and intuition

The key observation is that **we only need to maintain one selected element from each of the `k` sorted lists at any given time**.

The smallest range covering these selected elements is determined by:

- The minimum selected element.
- The maximum selected element.

We can use a **Min-Heap (Priority Queue)** to efficiently retrieve the minimum selected element, while maintaining the maximum selected element separately.

Whenever we advance one of the lists, we update our current range and check whether it is better than the previously discovered minimum range.

### Step 1: Understand the current window

Suppose we have three sorted lists:

```text
List 1: [4, 10, 15, 24, 26]
List 2: [0,  9, 12, 20]
List 3: [5, 18, 22, 30]
```

Initially, we select the first element from every list:

```text
List 1 -> 4
List 2 -> 0
List 3 -> 5
```

The selected elements are:

`[4, 0, 5]`

Therefore:

- Minimum = `0`
- Maximum = `5`

Our current range is:

`[0, 5]`

This range contains at least one element from every list.

The important idea is that we maintain this property throughout the algorithm: **every valid candidate window must contain at least one selected element from each list.**

### Step 2: Use a Min-Heap to track the smallest element

We need an efficient way to retrieve the smallest selected element.

For this, we use a min-heap:

```cpp
priority_queue<
    pair<int, int>,
    vector<pair<int, int>>,
    greater<pair<int, int>>
> pq;
```

Each heap element stores:

`{value, listIndex}`

For example, initially, the heap contains:

```text
{4, 0}
{0, 1}
{5, 2}
```

The heap always gives us access to the smallest selected value through:

```cpp
pq.top()
```

We also maintain:

```cpp
int currentEnd;
```

This stores the maximum element among the currently selected elements.

Why don't we use another heap to find the maximum?

Because we only need to maintain the maximum, not repeatedly retrieve it from a collection.

Whenever we select a new element, we can simply update:

```cpp
if (numToAdd > currentEnd)
    currentEnd = numToAdd;
```

Since `currentEnd` represents the maximum encountered among the currently selected elements, it never decreases.

### Step 3: Why do we always advance the list containing the minimum element?

This is the most important observation in the entire problem.

Suppose our currently selected elements are:

```text
List 1 -> 4
List 2 -> 0
List 3 -> 5
```

Our current range is:

`[0, 5]`

The smallest element is `0`, belonging to List 2.

Now, consider our options.

We want to potentially reduce the range.

The maximum is currently `5`.

If we advance List 1 or List 3, we would increase one of the selected elements, but the minimum would remain `0`.

Therefore, the range cannot become smaller.

In fact, increasing an element that isn't the minimum cannot improve the current range.

The only promising move is to advance List 2, because it contains the current minimum.

Its next element is `9`.

Our selected elements become:

```text
List 1 -> 4
List 2 -> 9
List 3 -> 5
```

The new range is:

`[4, 9]`

We have improved the range width from `5` to `5`? No, the width is still `5`.

However, the starting point has increased from `0` to `4`.

This illustrates why we must compare both range width and the starting point when widths are equal.

### Why can't we advance a different list?

Suppose the current selected elements are:

`[0, 4, 5]`

If we advance the element `4` to `9`, the selected elements become:

`[0, 9, 5]`

The new range is `[0, 9]`, which is wider.

If we advance `5` to `18`, the range becomes `[0, 18]`, which is even wider.

The minimum remains `0` in both cases.

Therefore, advancing the minimum is the only move that can potentially produce a better range.

This gives us our greedy strategy:

**Always remove the smallest element from the heap and replace it with the next element from the same list.**

### Step 4: Maintain the current indices of all lists

We create an auxiliary array:

```cpp
vector<int> currIndex(nums.size(), 0);
```

It stores the currently selected index for every list.

Initially, every list contributes its first element, so all indices are `0`.

Whenever we remove the smallest element from the heap, we advance the corresponding list:

```cpp
int listInd = pq.top().second;
pq.pop();

int nextInd = ++currIndex[listInd];
```

Now we know which element should be inserted next from that particular list.

### Step 5: Update the maximum and minimum

Once we retrieve the next element:

```cpp
int numToAdd = nums[listInd][nextInd];
pq.push({numToAdd, listInd});

if (numToAdd > currentEnd)
    currentEnd = numToAdd;
```

We insert the new element into the heap.

If the new element is greater than the previous maximum, we update `currentEnd`.

Why don't we need to decrease `currentEnd`?

Because we only remove the smallest element from the heap.

Since `currentEnd` represents the maximum selected element, removing the minimum cannot remove the maximum unless all selected elements are equal.

Even in that situation, the new element is inserted before we calculate the next range, and it cannot be smaller than the removed minimum because the list is sorted.

Therefore, the previous maximum remains valid.

Next, we retrieve the new minimum:

```cpp
currentStart = pq.top().first;
```

The heap guarantees that its top element is the smallest among all currently selected elements.

We now have the updated range:

`[currentStart, currentEnd]`

### Step 6: Compare the current range with the best range

We maintain:

```cpp
int bestStart, bestEnd;
int min_range;
```

These variables store the best range discovered so far.

There are two conditions under which we should update our answer:

**Condition 1: The new range is strictly smaller.**

```cpp
currentEnd - currentStart < min_range
```

In this case, we have found a range with a smaller width.

We update the best range.

**Condition 2: The new range has the same width but a smaller starting point.**

```cpp
(currentEnd - currentStart == min_range &&
 currentStart < bestStart)
```

The problem specifies that when two ranges have equal widths, we must choose the one with the smaller starting point.

Therefore, we must handle this tie-breaking condition explicitly.

Combining both conditions:

```cpp
if (((currentEnd - currentStart) == min_range &&
     currentStart < bestStart) ||
    ((currentEnd - currentStart) < min_range)) {

    bestStart = currentStart;
    bestEnd = currentEnd;
    min_range = currentEnd - currentStart;
}
```

### Step 7: Why do we stop when one list is exhausted?

Consider what happens when we remove the smallest element from the heap.

We try to retrieve the next element from its corresponding list.

```cpp
if (nextInd == nums[listInd].size())
    break;
```

If the list is exhausted, we cannot insert another element from it.

At this point, we can no longer maintain a selection containing at least one element from every list.

Why can't we simply continue?

Because every subsequent valid candidate would require an element from the exhausted list, and no more elements are available.

Furthermore, we always advance the list containing the current minimum.

Once that list is exhausted, there is no way to move beyond its current minimum while maintaining a valid selection.

Therefore, no future candidate can be generated, and we terminate the algorithm.

### Step 8: Why is the initial range necessary?

Before entering the main loop, we insert the first element from every list into the heap.

During this initialization, we also calculate the maximum among those elements.

```cpp
int currentStart, currentEnd = nums[0][0];

for (int i = 0; i < nums.size(); i++) {
    pq.push({nums[i][0], i});

    if (nums[i][0] > currentEnd)
        currentEnd = nums[i][0];
}
```

After initialization:

- The heap contains one element from every list.
- `pq.top()` gives us the minimum.
- `currentEnd` gives us the maximum.

Therefore, we have our first valid range.

We initialize the best range using:

```cpp
currentStart = bestStart = pq.top().first;
bestEnd = currentEnd;

int min_range = bestEnd - bestStart;
```

This is important because the first valid range must also be considered as a possible answer.

## 2. Optimized C++ solution

```cpp
class Solution {
public:
    vector<int> smallestRange(vector<vector<int>>& nums) {
        int currentStart, currentEnd = nums[0][0];
        int bestStart, bestEnd;

        priority_queue<
            pair<int, int>,
            vector<pair<int, int>>,
            greater<pair<int, int>>
        > pq;

        vector<int> currIndex(nums.size(), 0);

        // Initialize the heap with the first element
        // from every list and find the initial maximum.
        for (int i = 0; i < nums.size(); i++) {
            pq.push({nums[i][0], i});

            if (nums[i][0] > currentEnd)
                currentEnd = nums[i][0];
        }

        // Initialize the first valid range.
        currentStart = bestStart = pq.top().first;
        bestEnd = currentEnd;

        int min_range = bestEnd - bestStart;

        while (true) {
            // Retrieve and remove the smallest element.
            int listInd = pq.top().second;
            pq.pop();

            // Advance the corresponding list.
            int nextInd = ++currIndex[listInd];

            // Stop if the list is exhausted.
            if (nextInd == nums[listInd].size())
                break;

            // Insert the next element from the same list.
            int numToAdd = nums[listInd][nextInd];
            pq.push({numToAdd, listInd});

            // Update the maximum selected element.
            if (numToAdd > currentEnd)
                currentEnd = numToAdd;

            // Retrieve the new minimum.
            currentStart = pq.top().first;

            // Update the best range if necessary.
            if (((currentEnd - currentStart) == min_range &&
                 currentStart < bestStart) ||
                ((currentEnd - currentStart) < min_range)) {

                bestStart = currentStart;
                bestEnd = currentEnd;
                min_range = currentEnd - currentStart;
            }
        }

        return {bestStart, bestEnd};
    }
};
```

---

## 3. Time complexity analysis

Let:

- `k` = Number of sorted lists.
- `N` = Total number of elements across all lists.

In other words:

`N = nums[0].size() + nums[1].size() + ... + nums[k-1].size()`

There are two main parts to consider.

### Part 1: Initializing the min-heap

```cpp
for (int i = 0; i < nums.size(); i++) {
    pq.push({nums[i][0], i});

    if (nums[i][0] > currentEnd)
        currentEnd = nums[i][0];
}
```

The loop executes `k` times because we insert the first element from every list.

Each insertion into a priority queue containing at most `k` elements takes O(log k) time.

Therefore:

`O(k * log k)`

Finding the maximum during initialization takes O(1) per iteration and is already covered by the loop's complexity.

**Time complexity: O(k log k)**

### Part 2: Processing the remaining elements

```cpp
while (true) {
    int listInd = pq.top().second;
    pq.pop();

    int nextInd = ++currIndex[listInd];

    if (nextInd == nums[listInd].size())
        break;

    int numToAdd = nums[listInd][nextInd];
    pq.push({numToAdd, listInd});

    // Remaining operations.
}
```

The loop repeatedly removes the smallest element and inserts the next element from the same list.

Each priority queue operation takes O(log k) time because the heap contains at most `k` elements.

Now, how many times can this loop execute?

Each iteration advances the index of exactly one list.

Since every list contains a finite number of elements, and every index is advanced at most once, the total number of iterations cannot exceed `N`.

More precisely, each list's elements are processed until that list is exhausted, and the algorithm terminates as soon as the first list runs out.

Therefore, the total number of heap removals and insertions is O(N).

Each iteration performs a constant number of additional operations, such as:

- Updating the current maximum.
- Retrieving the current minimum.
- Calculating the range width.
- Comparing the current range with the best range.

These operations take O(1) time.

Therefore:

**Time complexity: O(N log k)**

### Overall time complexity

Combining both parts:

`O(k log k) + O(N log k)`

Since every list contains at least one element, `k <= N`.

Therefore, we can simplify:

**Overall time complexity: O(N log k)**

This is efficient because we never sort the combined elements again. We take advantage of the fact that every individual list is already sorted.

---

## 4. Space complexity analysis

There are two main additional data structures.

### Part 1: Min-Heap

```cpp
priority_queue<
    pair<int, int>,
    vector<pair<int, int>>,
    greater<pair<int, int>>
> pq;
```

We initially insert exactly one element from each of the `k` lists.

During the algorithm, we remove one element before inserting its replacement.

Therefore, the heap never contains more than `k` elements.

Each heap element stores:

- The integer value.
- The corresponding list index.

Therefore:

**Space complexity: O(k)**

### Part 2: Current index array

```cpp
vector<int> currIndex(nums.size(), 0);
```

This array maintains one current index for each of the `k` lists.

Therefore, it contains `k` integer elements.

**Space complexity: O(k)**

### Other variables

Variables such as `currentStart`, `currentEnd`, `bestStart`, `bestEnd`, `min_range`, `listInd`, and `nextInd` occupy constant space.

The input lists are not counted as auxiliary space because they are provided as input.

### Overall auxiliary space complexity

Combining the two data structures:

`O(k) + O(k)`

Therefore:

**Overall auxiliary space complexity: O(k)**

---

## 5. Final complexity

Let `N` represent the total number of elements across all lists and `k` represent the number of lists.

| Complexity | Result |
|---|---|
| Time | O(N log k) |
| Auxiliary space | O(k) |

**Key optimization:** Instead of merging all lists into a single array and sorting them, we use a min-heap to maintain the smallest currently selected element from each list. We always advance the list containing that minimum because advancing any other list cannot improve the current range. This allows us to examine candidate ranges efficiently using O(N log k) time.

**Important pattern:** When dealing with multiple sorted lists, a min-heap can efficiently track the smallest current element across all lists. This technique is particularly useful for K-way merging, finding the smallest range covering multiple lists, and problems involving simultaneous traversal of sorted sequences.
