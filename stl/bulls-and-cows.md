# Bulls and Cows

- **Platform**: [LeetCode](https://leetcode.com/problems/bulls-and-cows/description/)
- **Other Tags**: `Hash Table`, `String`, `Counting`

## 1. Approach and Intuition

We are given two strings:

- `secret`: the actual number.
- `guess`: the number guessed by our friend.

We need to calculate:

- **Bulls (`x`)**: Digits that match at the same index.
- **Cows (`y`)**: Digits that exist in both strings but appear at different indices.

An important detail is that both strings can contain duplicate digits. Therefore, we cannot simply check whether a digit exists in the other string. We must also make sure that we do not count the same occurrence multiple times.

### Step 1: Count bulls immediately

We traverse both strings using the same index.

```cpp
if (secret[i] == guess[i]) {
    x += 1;
}
```

If the digits match at the same position, we have found a bull.

There is no reason to consider these digits again when counting cows. They have already been matched correctly.

Therefore, we process the remaining digits only when:

```cpp
secret[i] != guess[i]
```

### Step 2: Understand the two maps

Your solution maintains two frequency maps:

```cpp
unordered_map<char, int> secret_mp;
unordered_map<char, int> guess_mp;
```

Their purpose is to keep track of unmatched digits encountered so far.

- `secret_mp`: Unmatched digits from `secret` that have not yet found a corresponding digit in `guess`.
- `guess_mp`: Unmatched digits from `guess` that have not yet found a corresponding digit in `secret`.

Think of these maps as two collections of digits waiting to be matched.

For example, suppose we have encountered an unmatched `1` in `secret`.

We store it in:

```cpp
secret_mp['1'] = 1;
```

If we later encounter an unmatched `1` in `guess`, we can match the two occurrences and count one cow.

The important part is that we consume the existing occurrence when we find a match. This prevents duplicate digits from being counted more than once.

### Step 3: Process the unmatched secret digit

Consider this part:

```cpp
if (guess_mp[secret[i]] == 0) {
    secret_mp[secret[i]] += 1;
}
else {
    y += 1;
    guess_mp[secret[i]] -= 1;
}
```

We are processing the digit from `secret[i]`.

There are two possibilities:

**Case 1: A corresponding unmatched digit does not exist in `guess_mp`.**

```cpp
if (guess_mp[secret[i]] == 0)
```

We cannot form a cow yet, so we store this digit in `secret_mp`.

```cpp
secret_mp[secret[i]] += 1;
```

This means that we have one unmatched occurrence of this digit from the secret string.

**Case 2: A corresponding unmatched digit already exists in `guess_mp`.**

```cpp
else {
    y += 1;
    guess_mp[secret[i]] -= 1;
}
```

We have found a matching occurrence from the guess string.

Therefore:

1. Increment the cow count.
2. Decrease the unmatched guess frequency because that occurrence has now been matched.

Notice why decrementing matters: if the guess contains duplicate digits, one occurrence must not be used to form multiple cows.

### Step 4: Process the unmatched guess digit

The second part does exactly the same thing in the opposite direction:

```cpp
if (secret_mp[guess[i]] == 0) {
    guess_mp[guess[i]] += 1;
}
else {
    y += 1;
    secret_mp[guess[i]] -= 1;
}
```

Now we are processing `guess[i]`.

- If there is no unmatched occurrence in `secret_mp`, we store this digit in `guess_mp`.
- Otherwise, we have found a matching occurrence, so we increment `y` and consume that occurrence from `secret_mp`.

Together, these two operations ensure that every unmatched occurrence can participate in at most one cow.

### Step 5: Why do we need both maps?

The two maps allow us to match digits regardless of which string contains the digit first during traversal.

For example, consider:

```text
secret = "1807"
guess  = "7810"
```

There are no bulls.

As we traverse:

| Index | Secret digit | Guess digit | What happens |
|---|---|---|---|
| 0 | 1 | 7 | Store `1` in secret map and `7` in guess map |
| 1 | 8 | 8 | This is actually a bull |
| 2 | 0 | 1 | Match the `1` from the secret map; store `0` in secret map |
| 3 | 7 | 0 | Match the `7` from the guess map; match the `0` from the secret map |

The final result is:

```text
1A3B
```

The example also illustrates why we must exclude bulls from the cow-matching process.

### Step 6: Construct the answer

Once we finish traversing the strings, we have both counts:

- `x`: number of bulls.
- `y`: number of cows.

We construct the required output:

```cpp
string ans = to_string(x) + 'A' + to_string(y) + 'B';
```

For example, if `x = 1` and `y = 3`, the result is:

```text
1A3B
```

---

## 2. Optimized C++ Solution

Your original solution is correct. Since the input contains only decimal digits, however, we can replace the two `unordered_map`s with two fixed-size arrays of length 10.

This avoids hashing and dynamic map operations while preserving the same matching logic.

```cpp
class Solution {
public:
    string getHint(string secret, string guess) {
        int length = secret.size();
        int x = 0, y = 0;

        int secret_freq[10] = {0};
        int guess_freq[10] = {0};

        for (int i = 0; i < length; i++) {
            if (secret[i] == guess[i]) {
                x++;
            }
            else {
                int s = secret[i] - '0';
                int g = guess[i] - '0';

                if (guess_freq[s] > 0) {
                    y++;
                    guess_freq[s]--;
                }
                else {
                    secret_freq[s]++;
                }

                if (secret_freq[g] > 0) {
                    y++;
                    secret_freq[g]--;
                }
                else {
                    guess_freq[g]++;
                }
            }
        }

        return to_string(x) + 'A' + to_string(y) + 'B';
    }
};
```

**Why are arrays suitable here?**

The strings contain only characters from `'0'` to `'9'`. That means there are exactly 10 possible digit values.

We can convert a character into its corresponding integer index using:

```cpp
int digit = secret[i] - '0';
```

For example:

- `'0' - '0'` gives `0`.
- `'5' - '0'` gives `5`.
- `'9' - '0'` gives `9`.

Consequently, an array of size 10 is sufficient to store every possible digit frequency.

The matching logic remains exactly the same; only the data structure changes.

---

## 3. Time Complexity Analysis

Let `n` be the length of the strings.

### A. Initializing the frequency arrays

```cpp
int secret_freq[10] = {0};
int guess_freq[10] = {0};
```

Both arrays have a fixed size of 10.

Therefore:

**O(1)**

### B. Traversing the strings

```cpp
for (int i = 0; i < length; i++)
```

The loop executes exactly `n` times.

During each iteration, we perform:

- One comparison to check for a bull.
- A constant number of array accesses.
- A constant number of increments or decrements.

All these operations take O(1) time per iteration.

Therefore:

**O(n)**

### C. Constructing the answer

```cpp
return to_string(x) + 'A' + to_string(y) + 'B';
```

Since the input length is at most 1000, both counts contain a bounded number of digits.

Therefore, constructing the result takes **O(1)** time.

### Overall Time Complexity

Combining everything:

\[
O(1) + O(n) + O(1) = O(n)
\]

**Final Time Complexity: O(n)**

---

## 4. Space Complexity Analysis

### A. Frequency arrays

```cpp
int secret_freq[10] = {0};
int guess_freq[10] = {0};
```

We maintain two arrays, each containing exactly 10 integers.

Their sizes do not depend on the input length.

Therefore:

**O(1)**

### B. Other variables

```cpp
int length;
int x, y;
int s, g;
```

These are a fixed number of integer variables.

Therefore:

**O(1)**

### C. Result string

The result contains two counts, along with the characters `'A'` and `'B'`.

Since the input length is bounded by 1000, the result has a bounded length.

Therefore:

**O(1)**

### Overall Auxiliary Space Complexity

\[
O(1) + O(1) + O(1) = O(1)
\]

**Final Auxiliary Space Complexity: O(1)**

---

## 5. Final Complexity Summary

| Complexity | Result | Explanation |
|---|---|---|
| Time | O(n) | One traversal of both strings |
| Auxiliary Space | O(1) | Two fixed-size frequency arrays |

### Important Takeaways

1. **Match bulls immediately:** Once two digits match at the same position, they should not participate in cow matching.
2. **Handle duplicates using frequencies:** Checking only whether a digit exists is insufficient. We must track how many unmatched occurrences are available.
3. **Consume matched occurrences:** Decrementing a frequency after forming a cow ensures that an occurrence cannot be counted more than once.
4. **Use the input constraints:** Since there are only 10 possible digits, fixed-size arrays are more suitable than `unordered_map`.
5. **Optimal complexity:** We must inspect the characters to determine their matches, so O(n) time is optimal. The fixed digit alphabet also allows O(1) auxiliary space.
