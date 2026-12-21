# Maximum Score From Removing Stones

## 1. Approach and Intuition

We are given three piles containing `a`, `b`, and `c` stones.

In each move:
- We must choose two different non-empty piles.
- We remove exactly one stone from each.
- We earn one point.

We need to maximize the total number of moves.

The key observation is:

**Every move consumes exactly two stones, and we can only make a move while at least two piles are non-empty.**

This gives us two important limitations.

### Step 1: Calculate the total number of stones

Let:

```
sum = a+b+c
```

Since every move consumes exactly two stones, the maximum number of moves cannot exceed:

```
score <= floor(sum / 2)
```

Why?

Because if we have 12 stones, for example, we can make at most 6 moves. Every move requires two stones, so we cannot make more than 6 moves regardless of how we distribute the stones.

This gives us our first upper bound:

```
score <= floor(sum / 2)
```

However, there is another limitation.

### Step 2: Understand the largest pile

Let:

```
maxPile = max(a, b, c)
```

The other two piles together contain:

```
otherPiles = sum-maxPile
```

Now consider an important rule:

**Every move must consume one stone from at least one of the two smaller piles.**

Actually, every move consumes stones from two different piles, so the largest pile cannot be used by itself.

This means that the total number of moves can never exceed the combined number of stones in the other two piles.

Therefore:

```
score <= otherPiles
```

This gives us our second upper bound.

### Step 3: Combine the two limitations

We now have two upper bounds:

```
score <= floor(sum / 2)
score <= otherPiles
```

and:

```
otherPiles = sum - maxPile
```

Therefore, the maximum possible score is:

```
score = min(floor(sum / 2), otherPiles)
```

This is the central formula behind your solution.

Let's understand why these two cases are sufficient.

### Step 4: Case 1 — The largest pile dominates

Suppose:

```text
a = 1
b = 8
c = 8
```

Then:

```text
sum = 17
maxPile = 8
otherPiles = 17 - 8 = 9
```

Our two upper bounds are:

```text
sum / 2 = 8
otherPiles = 9
```

The smaller bound is 8.

So:

```
answer = 8
```

We can achieve this by repeatedly taking one stone from the second and third piles:

```text
(1, 8, 8)
(1, 7, 7)
(1, 6, 6)
(1, 5, 5)
(1, 4, 4)
(1, 3, 3)
(1, 2, 2)
(1, 1, 1)
(1, 0, 0)
```

We made 8 moves.

Notice that the first pile remains untouched. Once the other two piles are empty, we cannot make another move.

This demonstrates why the total number of stones in the two smaller piles can limit the score.

### Step 5: Case 2 — The largest pile does not dominate

Suppose:

```text
a = 2
b = 4
c = 6
```

Then:

```text
sum = 12
maxPile = 6
otherPiles = 6
```

Our two upper bounds are:

```text
sum / 2 = 6
otherPiles = 6
```

Therefore:

```
answer = 6
```

We can achieve this by pairing the piles appropriately:

```text
(2, 4, 6)
(1, 4, 5)
(0, 4, 4)
(0, 3, 3)
(0, 2, 2)
(0, 1, 1)
(0, 0, 0)
```

We successfully use all 12 stones, making 6 moves.

Now consider a more balanced example:

```text
a = 4
b = 4
c = 6
```

Here:

```text
sum = 14
maxPile = 6
otherPiles = 8
```

Our bounds are:

```text
sum / 2 = 7
otherPiles = 8
```

The answer is 7.

We can use all 14 stones, making 7 moves.

The important observation is that when the largest pile is not too large, we can keep pairing stones from different piles until at most one pile remains non-empty.

---

## 2. Understanding Your C++ Solution

Your implementation is:

```cpp
class Solution {
public:
    int maximumScore(int a, int b, int c) {
        int max_num = max(max(a, b), c);
        int mySum = a + b + c;

        if (mySum - max_num < max_num)
            return mySum - max_num;
        else
            return mySum / 2;
    }
};
```

Let's break it down.

### Step 1: Find the largest pile

```cpp
int max_num = max(max(a, b), c);
```

This finds the largest of the three pile sizes.

We need this because the largest pile is the one that can potentially become the limiting factor.

### Step 2: Calculate the total number of stones

```cpp
int mySum = a + b + c;
```

This gives us the total number of stones across all three piles.

### Step 3: Check whether the largest pile dominates

```cpp
if (mySum - max_num < max_num)
```

Here:

```cpp
mySum - max_num
```

represents the total number of stones in the two smaller piles.

The condition checks whether:

```
otherPiles < maxPile
```

In other words, it checks whether the largest pile contains more stones than the other two piles combined.

If this condition is true, the smaller two piles together limit the number of possible moves.

Therefore, we return:

```cpp
return mySum - max_num;
```

Otherwise, the total number of stones is the limiting factor, and we return:

```cpp
return mySum / 2;
```

Since `mySum` is `a + b + c`, integer division computes the same value as:

```
floor(sum / 2)
```

### Step 4: Simplify the implementation

Your conditional is effectively calculating the minimum of two values.

We can express the exact same logic more directly:

```cpp
class Solution {
public:
    int maximumScore(int a, int b, int c) {
        int sum = a + b + c;
        int maxPile = max({a, b, c});

        return min(sum - maxPile, sum / 2);
    }
};
```

This is a little cleaner because the formula is visible directly in the code.

Both implementations have the same complexity.

---

## 3. Time Complexity Analysis

Let the number of piles be `3`.

### A. Finding the maximum

```cpp
int max_num = max(max(a, b), c);
```

We perform two comparisons to find the largest value.

Since the number of piles is fixed, this takes:

**O(1)**

### B. Calculating the sum

```cpp
int mySum = a + b + c;
```

We perform two additions.

This takes:

**O(1)**

### C. Evaluating the condition and returning the result

```cpp
if (mySum - max_num < max_num)
```

This involves a subtraction and a comparison.

Both take constant time.

Therefore:

**O(1)**

### Overall Time Complexity

```
O(1) + O(1) + O(1) = O(1)
```

**Final Time Complexity: O(1)**

The algorithm performs a fixed number of arithmetic operations, regardless of the values of `a`, `b`, and `c`.

---

## 4. Space Complexity Analysis

We only use a fixed number of variables:

```cpp
int max_num;
int mySum;
```

No arrays, maps, heaps, or additional data structures are required.

Therefore:

**Final Auxiliary Space Complexity: O(1)**

---

## 5. Final Complexity Summary

| Complexity | Result | Explanation |
|---|---|---|
| Time | O(1) | Fixed number of comparisons and arithmetic operations |
| Auxiliary Space | O(1) | Only a fixed number of variables |

### Important Takeaways

1. **Every move consumes two stones:** This gives us the upper bound `sum / 2`.
2. **The largest pile can become a bottleneck:** Every move must also consume a stone from one of the other two piles, giving us the upper bound `sum - maxPile`.
3. **Take the smaller upper bound:** The answer is `min(sum / 2, sum - maxPile)`.
4. **No simulation is necessary:** We can calculate the optimal score directly.
5. **Optimal complexity:** The solution runs in O(1) time and O(1) auxiliary space.
