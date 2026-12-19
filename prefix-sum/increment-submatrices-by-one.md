# Increment Submatrices by One

- **Platform**: [LeetCode](https://leetcode.com/problems/increment-submatrices-by-one/description/)
- **Other Tags**: `Array`, `Matrix`

## 1. Approach and intuition

The key observation is that **we don't need to increment every individual cell inside each queried submatrix immediately**.

Instead, we can use a **2D Difference Array** to record the effect of each rectangular update using only four operations.

After processing all queries, we reconstruct the actual matrix using a 2D prefix sum.

### Why not directly update every cell?

Suppose we have a query:

`[row1, col1, row2, col2]`

This means that every cell inside the specified rectangle must be incremented by `1`.

A straightforward approach would involve two nested loops for every query, traversing the entire submatrix and incrementing its elements.

In the worst case:

- There can be `q` queries.
- Each query can cover almost the entire `n x n` matrix.
- Therefore, each query could require O(n²) operations.

The overall time complexity would become:

`O(q * n²)`

Instead, we can process each rectangular update in constant time using a 2D Difference Array.

### Step 1: Understand the 2D Difference Array

In a normal 1D Difference Array, instead of updating every element inside a range `[l, r]`, we perform two operations:

- Add `1` at index `l`.
- Subtract `1` at index `r + 1`.

This marks where the increment starts and where it stops.

After processing all updates, we calculate the prefix sum to reconstruct the actual array.

We can extend the same idea to two dimensions.

For a rectangular update:

`[row1, col1, row2, col2]`

we perform four operations:

```cpp
mat[row1][col1]++;
mat[row1][col2 + 1]--;
mat[row2 + 1][col1]--;
mat[row2 + 1][col2 + 1]++;
```

Let's understand why these four operations work.

### Step 2: Why do we update four corners?

Consider a rectangle whose top-left corner is `(row1, col1)` and bottom-right corner is `(row2, col2)`.

We want to add `1` to every cell inside this rectangle.

The four updates are:

**1. Top-left corner:**

```cpp
mat[row1][col1]++;
```

We add `1` at the beginning of the rectangle.

This marks where the increment starts.

**2. Right boundary:**

```cpp
mat[row1][col2 + 1]--;
```

We subtract `1` immediately after the rectangle's right boundary.

This cancels the increment for columns beyond `col2`.

**3. Bottom boundary:**

```cpp
mat[row2 + 1][col1]--;
```

We subtract `1` immediately after the rectangle's bottom boundary.

This cancels the increment for rows beyond `row2`.

**4. Bottom-right corner:**

```cpp
mat[row2 + 1][col2 + 1]++;
```

Why do we need this fourth operation?

Because the previous two subtraction operations overlap beyond the rectangle.

At the bottom-right outside corner, the increment has effectively been cancelled twice.

We add `1` back to compensate for that double subtraction.

This ensures that the net contribution is exactly `1` inside the specified rectangle and `0` outside it.

### Step 3: Why do we create an (n + 1) x (n + 1) matrix?

Our implementation creates:

```cpp
vector<vector<int>> mat(n + 1, vector<int>(n + 1, 0));
```

Notice that the matrix has one additional row and one additional column.

Why?

Because our difference updates access:

- `row2 + 1`
- `col2 + 1`

The constraints allow `row2` and `col2` to be equal to `n - 1`.

Therefore, these expressions can become `n`.

For example, if `row2 = n - 1`, then:

`row2 + 1 = n`

If we had created a matrix of size `n x n`, accessing row `n` would be out of bounds.

The extra row and column provide the necessary space for these boundary updates.

They act as a buffer for recording where increments stop.

### Step 4: Reconstruct the actual matrix using 2D prefix sums

After processing all queries, our matrix does not yet contain the final cell values.

It only contains the difference information.

We now need to reconstruct the actual matrix using a 2D prefix sum.

For every cell `(i, j)`, the reconstruction formula is:

`mat[i][j] += top + left - diagonal`

Where:

- `top` = Value of the cell immediately above: `mat[i-1][j]`.
- `left` = Value of the cell immediately to the left: `mat[i][j-1]`.
- `diagonal` = Value of the top-left diagonal cell: `mat[i-1][j-1]`.

Therefore, the complete formula is:

`mat[i][j] = mat[i][j] + mat[i-1][j] + mat[i][j-1] - mat[i-1][j-1]`

### Why do we subtract the diagonal?

When we add the top and left values, their overlapping region has already been counted twice.

The diagonal prefix represents that overlapping region.

Therefore, we subtract it once to avoid double-counting.

This is the standard 2D prefix sum formula, with the original difference value included in the calculation.

### Handling the first row and first column

For cells in the first row, there is no cell above them.

Similarly, for cells in the first column, there is no cell to their left.

We handle these boundary cases using conditional checks:

```cpp
int top = (i > 0) ? mat[i-1][j] : 0;
int left = (j > 0) ? mat[i][j-1] : 0;
int diagonal = (i > 0 && j > 0) ? mat[i-1][j-1] : 0;
```

If a neighbouring cell doesn't exist, we simply treat its contribution as zero.

After applying the formula to every cell, the matrix contains the required final values.

### Step 5: Remove the extra row and column

Our matrix was initially created with dimensions `(n + 1) x (n + 1)`.

However, the actual answer must have dimensions `n x n`.

Therefore, after reconstructing the first `n` rows and columns, we remove the extra column from each row:

```cpp
mat[i].pop_back();
```

Then we remove the extra row:

```cpp
mat.pop_back();
```

Now the matrix has the required dimensions and can be returned.

## 2. Optimized C++ solution

```cpp
class Solution {
public:
    vector<vector<int>> rangeAddQueries(int n, vector<vector<int>>& queries) {
        vector<vector<int>> mat(n + 1, vector<int>(n + 1, 0));

        int row1, col1, row2, col2;

        // Apply all rectangular updates using 2D difference array.
        for (int i = 0; i < queries.size(); i++) {
            row1 = queries[i][0];
            col1 = queries[i][1];
            row2 = queries[i][2];
            col2 = queries[i][3];

            mat[row1][col1]++;
            mat[row1][col2 + 1]--;
            mat[row2 + 1][col1]--;
            mat[row2 + 1][col2 + 1]++;
        }

        // Reconstruct the actual matrix using 2D prefix sums.
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                int top = (i > 0) ? mat[i - 1][j] : 0;
                int left = (j > 0) ? mat[i][j - 1] : 0;
                int diagonal = (i > 0 && j > 0) ? mat[i - 1][j - 1] : 0;

                mat[i][j] += top + left - diagonal;
            }

            // Remove the extra column.
            mat[i].pop_back();
        }

        // Remove the extra row.
        mat.pop_back();

        return mat;
    }
};
```

---

## 3. Time complexity analysis

Let:

- `n` = Dimension of the square matrix.
- `q` = Number of queries.

There are three main parts to consider.

### Part 1: Initializing the matrix

```cpp
vector<vector<int>> mat(n + 1, vector<int>(n + 1, 0));
```

We create a matrix containing:

`(n + 1) * (n + 1)` integer elements.

Every element is initialized to zero.

Therefore:

`O((n + 1)²)`

Ignoring constants and lower-order terms:

**Time complexity: O(n²)**

### Part 2: Processing all queries

```cpp
for (int i = 0; i < queries.size(); i++) {
    row1 = queries[i][0];
    col1 = queries[i][1];
    row2 = queries[i][2];
    col2 = queries[i][3];

    mat[row1][col1]++;
    mat[row1][col2 + 1]--;
    mat[row2 + 1][col1]--;
    mat[row2 + 1][col2 + 1]++;
}
```

The loop processes all `q` queries.

For every query, we perform:

- Four coordinate accesses.
- Four constant-time updates to the difference matrix.

Each query therefore takes O(1) time.

Since there are `q` queries:

**Time complexity: O(q)**

This is the main advantage of the difference array.

Regardless of how large the queried submatrix is, each rectangular update requires only four operations.

### Part 3: Reconstructing the actual matrix

```cpp
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        int top = (i > 0) ? mat[i - 1][j] : 0;
        int left = (j > 0) ? mat[i][j - 1] : 0;
        int diagonal = (i > 0 && j > 0) ? mat[i - 1][j - 1] : 0;

        mat[i][j] += top + left - diagonal;
    }

    mat[i].pop_back();
}
```

We have two nested loops.

- The outer loop executes `n` times.
- The inner loop executes `n` times for every outer iteration.

Therefore, the total number of iterations is:

`n * n = n²`

Each iteration performs a constant number of operations.

The removal of the extra column and row also takes O(n) time in total.

Therefore:

**Time complexity: O(n²)**

### Overall time complexity

Combining all three parts:

`O(n²) + O(q) + O(n²)`

Ignoring constants:

**Overall time complexity: O(n² + q)**

Given the constraints:

- `n <= 500`
- `q <= 10⁴`

This approach efficiently handles the maximum input sizes.

---

## 4. Space complexity analysis

The primary additional data structure is the matrix:

```cpp
vector<vector<int>> mat(n + 1, vector<int>(n + 1, 0));
```

It contains:

`(n + 1) * (n + 1)` integer elements.

Therefore:

`O((n + 1)²) = O(n²)`

Other variables, such as `row1`, `col1`, `row2`, `col2`, `i`, and `j`, occupy constant space.

We don't create any additional data structures whose size depends on the number of queries.

The input `queries` is not counted as auxiliary space because it is provided as input.

**Overall auxiliary space complexity: O(n²)**

---

## 5. Final complexity

| Complexity | Result |
|---|---|
| Time | O(n² + q) |
| Auxiliary space | O(n²) |

**Key optimization:** Instead of incrementing every cell inside every queried submatrix, we use a 2D Difference Array to record each rectangular update using only four corner operations. After processing all queries, we reconstruct the final matrix using a 2D prefix sum.

**Important pattern:** Whenever multiple queries involve adding or subtracting a value over rectangular regions of a matrix, consider using a 2D Difference Array. It reduces each rectangular update from O(area) to O(1), followed by a single O(n²) reconstruction pass.
