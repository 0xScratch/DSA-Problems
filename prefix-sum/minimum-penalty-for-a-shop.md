# Minimum Penalty for a Shop

- **Platform**: [LeetCode](https://leetcode.com/problems/minimum-penalty-for-a-shop/description/)
- **Other Tags**: `String`

## 1. Approach and intuition

The key observation is that **we don't need to calculate the penalty from scratch for every possible closing hour**. Instead, we can keep track of how the penalty changes as we move the closing hour forward by one hour.

### Understanding the penalty

If the shop closes at hour `j`, the penalty consists of:

1. The number of `'N'` characters before hour `j` (shop is open but no customers arrive).
2. The number of `'Y'` characters from hour `j` onwards (shop is closed but customers arrive).

Therefore:

`Penalty(j) = PrefixN(j) + SuffixY(j)`

For example, consider:

`customers = "YYNY"`

If the shop closes at hour `0`, it never opens. Therefore, every `'Y'` contributes to the penalty.

Initial penalty = `3`.

We could calculate the penalty for every possible closing hour using prefix and suffix counts, but there's a more efficient way.

### Observe how the penalty changes

Instead of recalculating the penalty at every hour, consider what happens when we move the closing hour forward by one position.

We are effectively keeping the shop open for one additional hour.

There are only two possibilities:

- If the current character is `'Y'`, keeping the shop open avoids a penalty of `1`, because customers arrive during that hour. Therefore, the penalty **decreases by 1**.
- If the current character is `'N'`, keeping the shop open introduces a penalty of `1`, because no customers arrive during that hour. Therefore, the penalty **increases by 1**.

This gives us a simple rule:

| Character | Change in penalty |
|---|---|
| `'Y'` | -1 |
| `'N'` | +1 |

This observation allows us to calculate the next penalty using the previous penalty, without maintaining separate prefix counts.

### One-pass balance approach

We can take this optimization a step further.

Initially, instead of calculating the actual penalty, we can consider the penalty at closing hour `0` as our baseline.

Let:

- `balance` = change in penalty relative to closing at hour `0`.
- `min_balance` = smallest balance encountered so far.
- `ans` = earliest closing hour that produces this minimum balance.

Initially:

```cpp
int balance = 0;
int min_balance = 0;
int ans = 0;
```

Why is the initial balance zero?

Because we are measuring the change in penalty relative to the initial closing time, not the actual penalty itself.

Now traverse the string from left to right.

For every character:

- If it is `'Y'`, decrement `balance`.
- If it is `'N'`, increment `balance`.

After updating the balance, compare it with `min_balance`.

If:

`balance < min_balance`

we have found a closing hour that produces a smaller penalty than all previously considered closing hours.

Therefore, update:

```cpp
min_balance = balance;
ans = i + 1;
```

Notice that the closing hour is `i + 1`, not `i`, because processing the character at index `i` means we are considering keeping the shop open during hour `i` as well.

### Why do we use a strict less-than comparison?

We need to return the **earliest** closing hour when multiple closing hours produce the same minimum penalty.

By using:

```cpp
if (balance < min_balance)
```

we update the answer only when we discover a strictly smaller balance.

If another closing hour produces the same minimum balance, we leave the previous answer unchanged.

This automatically guarantees the earliest optimal closing hour.

### Why does minimizing the balance minimize the actual penalty?

Let:

- `P0` = actual penalty when closing at hour `0`.
- `balance` = cumulative change in penalty as we move the closing hour forward.

Then:

`Actual penalty = P0 + balance`

Since `P0` is constant throughout the traversal, minimizing the actual penalty is equivalent to minimizing the balance.

Therefore, we don't need to calculate the actual penalty at all!

We only need to find the smallest cumulative balance.

## 2. Optimized C++ solution

```cpp
class Solution {
public:
    int bestClosingTime(string customers) {
        int balance = 0;
        int min_balance = 0;
        int ans = 0;

        for (int i = 0; i < customers.size(); i++) {
            if (customers[i] == 'Y') balance--;
            else balance++;

            if (balance < min_balance) {
                min_balance = balance;
                ans = i + 1;
            }
        }

        return ans;
    }
};
```

---

## 3. Time complexity analysis

There is only one traversal of the input string.

### Part 1: Traversing the customer string

```cpp
for (int i = 0; i < customers.size(); i++)
```

The loop traverses all `n` characters of the string exactly once.

During each iteration, we perform:

- A character comparison.
- An increment or decrement of `balance`.
- A comparison with `min_balance`.
- A constant number of assignments when a new minimum is found.

All these operations take constant time, O(1).

Since the loop executes `n` times:

**Time complexity: O(n)**

### Overall time complexity

There are no additional loops, nested traversals, or operations that depend on the input size outside the main loop.

Therefore:

**Overall time complexity: O(n)**

---

## 4. Space complexity analysis

The algorithm maintains only three integer variables:

```cpp
int balance = 0;
int min_balance = 0;
int ans = 0;
```

Each variable occupies constant space, regardless of the input size.

We don't create any additional arrays, strings, hash tables, or other data structures.

Therefore:

**Overall auxiliary space complexity: O(1)**

---

## 5. Final complexity

| Complexity | Result |
|---|---|
| Time | O(n) |
| Auxiliary space | O(1) |

**Key optimization:** Instead of maintaining separate prefix counts of `'Y'` and `'N'` and recalculating the penalty at every closing hour, we track only the change in penalty. Each `'Y'` decreases the balance by 1, while each `'N'` increases it by 1. Finding the minimum cumulative balance gives us the optimal closing hour in a single traversal with constant auxiliary space.

**Important pattern:** When a quantity changes predictably as we move from one position to the next, consider tracking its incremental change instead of recalculating the entire quantity at every step.
