# `Part A: Permutation Matrices`

## `1. Row Exchanges`

### `1.1 Why row exchanges are needed in Gaussian elimination`

Gaussian elimination turns a matrix $A$ into an upper triangular matrix $U$ by subtracting multiples of one row from rows below it. At step $k$, we use the entry in position $(k,k)$, called the **pivot**, to eliminate everything below it in column $k$. The multiplier for row $i$ is

$$
\ell_{ik} = \frac{a_{ik}}{a_{kk}}
$$

This requires dividing by the pivot, so **the pivot must not be zero**. When the natural pivot is zero (or dangerously close to zero), we need a fallback: swap the pivot row with a lower row that has a usable entry. That swap is a **row exchange**.

Row exchanges do not change the solution set of $Ax = b$. They only reorder the equations. The equations

$$
\begin{aligned} 0x + 2y &= 4 \\ x + 3y &= 5 \end{aligned}
\qquad\text{and}\qquad
\begin{aligned} x + 3y &= 5 \\ 0x + 2y &= 4 \end{aligned}
$$

have exactly the same solution ($y = 2,\ x = -1$).

### `1.2 Handling zero pivots`

There are three situations when a zero appears in a pivot position:

| Situation | What happens | Outcome |
|---|---|---|
| A nonzero entry exists **below** the zero pivot in the same column | Swap rows to bring it up | Elimination continues; matrix is still invertible |
| All entries **at and below** the pivot in that column are zero | No row exchange can help | The matrix is **singular** (no full set of pivots); $A^{-1}$ does not exist |
| The pivot is zero only because of an earlier elimination step | Swap with a later row if possible | Same two cases as above |

**Example (fixable by a row exchange):**

$$
A = \begin{bmatrix} 0 & 2 \\ 1 & 3 \end{bmatrix}
\;\xrightarrow{\;R_1 \leftrightarrow R_2\;}\;
\begin{bmatrix} 1 & 3 \\ 0 & 2 \end{bmatrix} = U
$$

The matrix is already upper triangular after one swap, with pivots $1$ and $2$.

**Example (zero pivot appearing mid-elimination):**

$$
A = \begin{bmatrix} 1 & 1 & 1 \\ 2 & 2 & 5 \\ 4 & 6 & 8 \end{bmatrix}
$$

Eliminate column 1: $R_2 \leftarrow R_2 - 2R_1$, $R_3 \leftarrow R_3 - 4R_1$:

$$
\begin{bmatrix} 1 & 1 & 1 \\ 0 & 0 & 3 \\ 0 & 2 & 4 \end{bmatrix}
$$

The second pivot is $0$, but row 3 has a nonzero entry (2) below it. Swap $R_2 \leftrightarrow R_3$:

$$
U = \begin{bmatrix} 1 & 1 & 1 \\ 0 & 2 & 4 \\ 0 & 0 & 3 \end{bmatrix}
$$

Three pivots ($1, 2, 3$) means the matrix is invertible.

**Example (not fixable, singular):**

$$
\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}
\to
\begin{bmatrix} 1 & 2 \\ 0 & 0 \end{bmatrix}
$$

There is no nonzero entry below the second pivot position, so elimination fails permanently. Only one pivot exists.

### `1.3 Partial pivoting`

Even when a pivot is nonzero, a **tiny** pivot is a problem on a computer. Dividing by a tiny number produces a huge multiplier, which magnifies rounding errors.

**Partial pivoting** is the standard remedy:

> At step $k$, look down column $k$ (from row $k$ to row $n$), choose the entry with the **largest absolute value**, and swap that row into the pivot position.

Why it helps:
- Every multiplier satisfies $|\ell_{ik}| \le 1$, which keeps numbers from growing wildly.
- It makes elimination numerically stable in practice.
- It also guarantees we never pick a zero pivot unless the column is truly all zeros (the singular case).

**Illustration:** For $\begin{bmatrix} 0.0001 & 1 \\ 1 & 1 \end{bmatrix}$, the pivot $0.0001$ is nonzero, but the multiplier would be $10{,}000$. Partial pivoting swaps the rows first so the pivot is $1$ and the multiplier is $0.0001$.

**Algorithm sketch:**

```
for k = 1 .. n-1:
    p = row index in k..n with the largest |A[i][k]|
    if A[p][k] == 0: matrix is singular, stop
    swap row k and row p      # record the swap in P
    for i = k+1 .. n:
        l[i][k] = A[i][k] / A[k][k]
        row_i = row_i - l[i][k] * row_k
```

---

## `2. Permutation Matrices (P)`

### `2.1 Definition`

A **permutation matrix** is a square matrix that has **exactly one entry equal to 1 in every row and every column**, with all other entries equal to 0.

Equivalently, it is the identity matrix with its **rows reordered**.

Examples:

$$
P_{12} = \begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix},
\qquad
P_{23} = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 0 & 1 \\ 0 & 1 & 0 \end{bmatrix},
\qquad
P = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 0 & 0 \end{bmatrix}
$$

The last one is a *cyclic* permutation (it is the product of two swaps).

**Non-examples:**

$$
\begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}
\quad\text{(two 1s in a row, column 2 has two 1s)},
\qquad
\begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}
\quad\text{(entry is not 1)}
$$

### `2.2 The identity matrix is a permutation matrix`

The identity $I$ is the permutation that does **nothing**: every row stays in its original place. It counts as one of the $n!$ permutation matrices of size $n \times n$.

$$
I_3 = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}
$$

### `2.3 Row reordering using P`

**Multiplying $PA$ reorders the rows of $A$.** If row $i$ of $P$ has its 1 in column $j$, then row $i$ of $PA$ equals row $j$ of $A$.

Example, swap rows 1 and 2:

$$
\begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}
\begin{bmatrix} a_1 & a_2 & a_3 \\ b_1 & b_2 & b_3 \\ c_1 & c_2 & c_3 \end{bmatrix}
=
\begin{bmatrix} b_1 & b_2 & b_3 \\ a_1 & a_2 & a_3 \\ c_1 & c_2 & c_3 \end{bmatrix}
$$

Example, cyclic shift:

$$
\begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 0 & 0 \end{bmatrix}
\begin{bmatrix} \text{row}_1 \\ \text{row}_2 \\ \text{row}_3 \end{bmatrix}
=
\begin{bmatrix} \text{row}_2 \\ \text{row}_3 \\ \text{row}_1 \end{bmatrix}
$$

> **Note:** Multiplying on the **right** ($AP$) reorders the **columns** of $A$ instead. In elimination we use $PA$ because we want to reorder equations (rows).

### `2.4 Inverse of a permutation matrix`

To undo a row reordering, apply the reverse reordering. For a single swap, the swap is its own inverse:

$$
P_{12}^{-1} = P_{12}
$$

For a general permutation matrix, the inverse is simply the **transpose**:

$$
P^{-1} = P^T
$$

Check with the cyclic example:

$$
P = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 0 & 0 \end{bmatrix},
\quad
P^T = \begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix},
\quad
P P^T = I
$$

---

## `3. Permutation Factorization`

### `3.1 LU factorization with row exchanges`

If elimination never needs a row exchange, then

$$
A = LU
$$

where $L$ is lower triangular (1s on the diagonal, with the multipliers $\ell_{ij}$ below) and $U$ is upper triangular (the pivots on its diagonal).

If row exchanges **are** needed, we can imagine performing **all the swaps first** on $A$, then eliminating with no further swaps. That gives the general factorization.

### `3.2 The factorization` $PA = LU$

$$
\boxed{PA = LU}
$$

- $P$: permutation matrix recording all row exchanges.
- $L$: lower triangular, unit diagonal, holds the multipliers.
- $U$: upper triangular, holds the pivots.

**Key theorem:** *For every invertible matrix $A$, there exists a permutation matrix $P$ such that $PA$ has an LU factorization.* In practice, partial pivoting finds such a $P$ automatically.

**Worked example** (continuing from section 1.2):

$$
A = \begin{bmatrix} 1 & 1 & 1 \\ 2 & 2 & 5 \\ 4 & 6 & 8 \end{bmatrix}
$$

The elimination needed a swap of rows 2 and 3, so

$$
P = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 0 & 1 \\ 0 & 1 & 0 \end{bmatrix},
\qquad
PA = \begin{bmatrix} 1 & 1 & 1 \\ 4 & 6 & 8 \\ 2 & 2 & 5 \end{bmatrix}
$$

Now eliminate on $PA$ with no further swaps:

- $R_2 \leftarrow R_2 - 4R_1$ gives multiplier $\ell_{21} = 4$
- $R_3 \leftarrow R_3 - 2R_1$ gives multiplier $\ell_{31} = 2$
- Second column below the pivot is already zero, so $\ell_{32} = 0$

$$
L = \begin{bmatrix} 1 & 0 & 0 \\ 4 & 1 & 0 \\ 2 & 0 & 1 \end{bmatrix},
\qquad
U = \begin{bmatrix} 1 & 1 & 1 \\ 0 & 2 & 4 \\ 0 & 0 & 3 \end{bmatrix}
$$

**Verification:**

$$
LU = \begin{bmatrix} 1 & 1 & 1 \\ 4 & 6 & 8 \\ 2 & 2 & 5 \end{bmatrix} = PA \quad\checkmark
$$

### `3.3 Solving` $Ax = b$ with $PA = LU$

Multiply $Ax = b$ by $P$ to get $PAx = Pb$, i.e. $LUx = Pb$. Then:

1. Compute $c = Pb$ (reorder the right-hand side).
2. **Forward substitution:** solve $Lc' = c$ for $c'$.
3. **Back substitution:** solve $Ux = c'$.

The expensive elimination ($\approx n^3/3$ operations) is done once. Each new right-hand side then costs only $\approx n^2$ operations.

### `3.4 Number of possible permutations:` $n!$

An $n \times n$ permutation matrix corresponds to choosing which column holds the 1 in row 1 ($n$ choices), then row 2 ($n-1$ remaining choices), and so on:

$$
n \times (n-1) \times \cdots \times 2 \times 1 = n!
$$

| $n$ | Number of permutation matrices |
|---|---|
| 1 | 1 |
| 2 | 2 |
| 3 | 6 |
| 4 | 24 |
| 5 | 120 |
| 10 | 3,628,800 |

For $n = 2$: $I$ and $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$.

For $n = 3$ the six matrices are $I,\ P_{12},\ P_{13},\ P_{23}$ and the two cyclic ones. These six form a **group** under multiplication: the product of any two permutation matrices is another permutation matrix, and every one has an inverse in the set.

---

## `4. Properties of Permutation Matrices`

### `4.1 Invertibility`

Every permutation matrix is **invertible**. Reason: reordering rows can always be undone by reordering them back. Also, its rows are the rows of $I$ in a different order, so it has $n$ pivots (full rank) and $\det P = \pm 1$.

- $\det P = +1$ for an **even** number of row swaps
- $\det P = -1$ for an **odd** number of row swaps

### `4.2 Transpose as inverse`

$$
\boxed{P^{-1} = P^T}
$$

This is a special case of an **orthogonal matrix**: a square matrix whose inverse equals its transpose. The columns of $P$ are orthonormal: each is a unit vector (a single 1) and different columns are perpendicular (their 1s are in different rows).

### 4.3 $P^TP = I$

Compute the $(i,j)$ entry of $P^TP$: it is the dot product of column $i$ of $P$ with column $j$ of $P$.

- If $i = j$: the column is a standard basis vector, so the dot product is $1$.
- If $i \ne j$: the 1s are in different rows, so the dot product is $0$.

Therefore

$$
P^TP = I \qquad\text{and also}\qquad PP^T = I
$$

### `4.4 Additional properties`

- **Product closure:** $P_1P_2$ is again a permutation matrix.
- **Preserves length:** $\|Px\| = \|x\|$ (only the order of the entries changes).
- **Sparse:** exactly $n$ nonzero entries, so storing $P$ as a list of $n$ indices is efficient.

---

# `Part B: Matrix Transposes`

## `5. Transpose of a Matrix`

### `5.1 Definition`

The **transpose** of an $m \times n$ matrix $A$ is the $n \times m$ matrix $A^T$ defined by

$$
(A^T)_{ij} = A_{ji}
$$

### `5.2 Rows become columns, columns become rows`

- Row $i$ of $A$ becomes column $i$ of $A^T$.
- Column $j$ of $A$ becomes row $j$ of $A^T$.
- Geometrically (for square matrices), entries are **flipped across the main diagonal**. Diagonal entries do not move.

$$
A = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{bmatrix}
\quad\Rightarrow\quad
A^T = \begin{bmatrix} 1 & 4 & 7 \\ 2 & 5 & 8 \\ 3 & 6 & 9 \end{bmatrix}
$$

### `5.3 Transpose of rectangular matrices`

For a non-square matrix, the **shape changes**: $m \times n$ becomes $n \times m$.

$$
B = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{bmatrix}_{2\times 3}
\quad\Rightarrow\quad
B^T = \begin{bmatrix} 1 & 4 \\ 2 & 5 \\ 3 & 6 \end{bmatrix}_{3\times 2}
$$

A column vector becomes a row vector (and vice versa):

$$
v = \begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix}
\quad\Rightarrow\quad
v^T = \begin{bmatrix} 1 & 2 & 3 \end{bmatrix}
$$

This gives the dot product as a matrix product: $u \cdot v = u^Tv$.

---

## `6. Properties of Transposes`

### `6.1 Double transpose`

$$
\boxed{(A^T)^T = A}
$$

Flipping twice returns every entry to its original place. Index proof: $((A^T)^T)_{ij} = (A^T)_{ji} = A_{ij}$.

### `6.2 Transpose of a product`

$$
\boxed{(AB)^T = B^TA^T}
$$

**The order reverses.** Shape check: if $A$ is $m \times n$ and $B$ is $n \times p$, then $AB$ is $m \times p$ and $(AB)^T$ is $p \times m$. On the right, $B^T$ is $p \times n$ and $A^T$ is $n \times m$, so $B^TA^T$ is $p \times m$. The shapes match. (Writing $A^TB^T$ would generally not even be defined.)

**Proof:**

$$
((AB)^T)_{ij} = (AB)_{ji} = \sum_k A_{jk}B_{ki} = \sum_k (B^T)_{ik}(A^T)_{kj} = (B^TA^T)_{ij}
$$

**Extension to more factors:** $(ABC)^T = C^TB^TA^T$.

### `6.3 Other useful properties`

| Property | Statement |
|---|---|
| Sum | $(A + B)^T = A^T + B^T$ |
| Scalar | $(cA)^T = cA^T$ |
| Inverse | $(A^{-1})^T = (A^T)^{-1}$ |
| Determinant | $\det(A^T) = \det(A)$ |

The inverse property follows from the product rule: $A^T(A^{-1})^T = (A^{-1}A)^T = I^T = I$.

This also explains why $P^{-1} = P^T$ is consistent: for permutation matrices, $(P^{-1})^T = (P^T)^T = P$, and $(P^T)^{-1} = P$.

---

## `7. Symmetric Matrices`

### `7.1 Definition`

A square matrix $A$ is **symmetric** if it equals its own transpose.

### `7.2 Condition:` $A^T = A$

In entries: $a_{ij} = a_{ji}$ for all $i, j$. The matrix is a mirror image of itself across the main diagonal.

$$
S = \begin{bmatrix} 1 & 7 & 3 \\ 7 & 4 & -5 \\ 3 & -5 & 6 \end{bmatrix} = S^T
$$

### `7.3 Identifying symmetric matrices`

Quick checklist:

1. Is the matrix **square**? If not, it cannot be symmetric.
2. Compare each entry above the diagonal with its mirror entry below the diagonal.
3. Diagonal entries can be anything, since they are their own mirror images.

Examples:

$$
\begin{bmatrix} 2 & 1 \\ 1 & 5 \end{bmatrix} \;\text{symmetric}
\qquad
\begin{bmatrix} 2 & 1 \\ 3 & 5 \end{bmatrix} \;\text{not symmetric}
\qquad
\begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} \;\text{symmetric (identity)}
$$

Common symmetric matrices: the identity $I$, any diagonal matrix, the zero matrix, and $A + A^T$ for any square $A$.

Note that permutation matrices are **not** generally symmetric (the cyclic one above is not), though simple swaps like $P_{12}$ are.

### `7.4 The product` $R^TR$

For **any** matrix $R$ (rectangular included), the product $R^TR$ is always **square and symmetric**.

**Proof:**

$$
(R^TR)^T = R^T(R^T)^T = R^TR
$$

using the product rule and the double-transpose rule.

**Shape:** if $R$ is $m \times n$, then $R^TR$ is $n \times n$. Likewise $RR^T$ is $m \times m$ and also symmetric.

**Example:**

$$
R = \begin{bmatrix} 1 & 2 \\ 0 & 3 \\ 4 & 1 \end{bmatrix},
\qquad
R^TR = \begin{bmatrix} 1 & 0 & 4 \\ 2 & 3 & 1 \end{bmatrix}
\begin{bmatrix} 1 & 2 \\ 0 & 3 \\ 4 & 1 \end{bmatrix}
= \begin{bmatrix} 17 & 6 \\ 6 & 14 \end{bmatrix}
$$

The result is symmetric, as predicted. Also, the diagonal entries are sums of squares (column lengths squared, e.g. $1^2 + 0^2 + 4^2 = 17$) and the off-diagonal entries are dot products between columns.

**Why it matters:** $R^TR$ appears in least-squares problems (the normal equations $A^TA\hat{x} = A^Tb$), covariance matrices in statistics, and the singular value decomposition.

---

# `Part C: Vector Spaces and Subspaces`

## `8. Introduction to Vector Spaces`

A **vector space** is a collection of objects (called vectors) that can be **added together** and **multiplied by scalars**, such that the results always stay inside the collection and the usual algebraic rules hold. The key idea is **closure**: you can never leave the space by adding vectors or scaling them.

### `8.2 Vectors and spaces of vectors`

A vector is not only an arrow or a list of numbers. Anything that obeys the vector rules qualifies. In this course, the main vectors are columns of numbers:

$$
v = \begin{bmatrix} v_1 \\ v_2 \\ \vdots \\ v_n \end{bmatrix}
$$

Other vector spaces exist too: spaces of matrices, polynomials, or functions.

### `8.3 Real vector spaces`

A **real** vector space uses real numbers as scalars. The space $\mathbb{R}^n$ consists of all column vectors with $n$ real components.

The formal rules (axioms) include: addition is commutative and associative, a zero vector exists, every vector has an additive inverse ($-v$), scalar multiplication distributes over vector addition and over scalar addition, and $1 \cdot v = v$.

### `8.4` $\mathbb{R}^2$ and $\mathbb{R}^3$

| Space | Vectors look like | Picture |
|---|---|---|
| $\mathbb{R}^1$ | $(x)$ | A number line |
| $\mathbb{R}^2$ | $\begin{bmatrix} x \\ y \end{bmatrix}$ | The flat $xy$-plane |
| $\mathbb{R}^3$ | $\begin{bmatrix} x \\ y \\ z \end{bmatrix}$ | Ordinary 3D space |
| $\mathbb{R}^n$ | $n$ components | Cannot be drawn, but algebra works the same |

Each vector can be drawn as an arrow from the origin to the point $(x, y)$ or $(x, y, z)$.

**Not a vector space (examples):**
- The positive quadrant of $\mathbb{R}^2$ (all $x, y \ge 0$): multiplying by $-1$ leaves the set.
- The set of vectors with integer components: multiplying by $\tfrac12$ leaves the set.

---

## `9. Vector Operations`

### `9.1 Vector addition`

Add component by component:

$$
\begin{bmatrix} 1 \\ 2 \end{bmatrix} + \begin{bmatrix} 3 \\ -1 \end{bmatrix} = \begin{bmatrix} 4 \\ 1 \end{bmatrix}
$$

Geometrically: place the tail of the second arrow at the head of the first (the parallelogram rule).

### `9.2 Scalar multiplication`

Multiply every component by the scalar $c$:

$$
3\begin{bmatrix} 1 \\ 2 \end{bmatrix} = \begin{bmatrix} 3 \\ 6 \end{bmatrix},
\qquad
-1\begin{bmatrix} 1 \\ 2 \end{bmatrix} = \begin{bmatrix} -1 \\ -2 \end{bmatrix}
$$

Geometrically: stretches, shrinks, or flips the arrow along its own line.

### `9.3 Linear combinations`

A **linear combination** of vectors $v_1, \dots, v_k$ is any vector of the form

$$
c_1v_1 + c_2v_2 + \cdots + c_kv_k
$$

This single idea combines both operations and is the foundation of almost everything in linear algebra.

**Example:** with $v_1 = (1,0)$ and $v_2 = (0,1)$, the combination $3v_1 + 2v_2 = (3, 2)$. Every vector in $\mathbb{R}^2$ can be reached this way.

The matrix-vector product is a linear combination of columns:

$$
Ax = x_1 \,(\text{col}_1) + x_2\,(\text{col}_2) + \cdots + x_n\,(\text{col}_n)
$$

### `9.4 The zero vector`

The **zero vector** $\mathbf{0} = (0, 0, \dots, 0)$ satisfies $v + \mathbf{0} = v$ for every $v$.

Facts:
- $0 \cdot v = \mathbf{0}$ for every vector $v$ (multiplying by the scalar zero).
- $v + (-v) = \mathbf{0}$.
- Every vector space contains exactly one zero vector.

---

## `10. Subspaces`

### `10.1 Meaning of subspaces`

A **subspace** is a vector space that lives **inside** a larger vector space. It is a subset that is itself closed under the vector operations, so it is a complete, self-contained vector space on its own.

### `10.2 Subspace of a vector space`

A subset $S$ of a vector space $V$ is a subspace if it satisfies:

1. $S$ contains the zero vector.
2. $S$ is closed under addition.
3. $S$ is closed under scalar multiplication.

(Conditions 2 and 3 can be merged into one: *every linear combination of vectors in $S$ stays in $S$*.)

### `10.3 Closure under addition`

If $u \in S$ and $v \in S$, then $u + v \in S$.

### `10.4 Closure under scalar multiplication`

If $v \in S$ and $c$ is any real number, then $cv \in S$.

### `10.5 Why the zero vector must belong to every subspace`

Take any vector $v$ in the subspace $S$ (assuming $S$ is nonempty). Closure under scalar multiplication lets us choose $c = 0$:

$$
0 \cdot v = \mathbf{0} \in S
$$

So the zero vector is forced to be there. Geometrically, **every subspace passes through the origin**.

This gives a fast test: *if a set does not contain $\mathbf{0}$, it is not a subspace.*

### `10.6 Examples and non-examples in` $\mathbb{R}^2$ and $\mathbb{R}^3$

**Subspaces of $\mathbb{R}^2$:**
- The origin alone, $\{\mathbf{0}\}$
- Any line through the origin
- All of $\mathbb{R}^2$

**Subspaces of $\mathbb{R}^3$:**
- The origin alone
- Any line through the origin
- Any plane through the origin
- All of $\mathbb{R}^3$

**Non-examples:**

| Set | Why it fails |
|---|---|
| A line **not** through the origin, e.g. $y = 2x + 1$ | Does not contain $\mathbf{0}$ |
| The first quadrant $\{x \ge 0, y \ge 0\}$ | Contains $\mathbf{0}$ and is closed under addition, but fails scalar multiplication: $(-1)(1,1) = (-1,-1)$ is outside |
| The union of the $x$-axis and $y$-axis | $(1,0) + (0,1) = (1,1)$ lies on neither axis, so addition fails |
| The unit circle | Does not contain $\mathbf{0}$; $2v$ leaves the circle |

---

## `11. Column Space`


The **column space** of a matrix $A$ is the set of **all linear combinations of the columns of $A$**. It is a subspace of $\mathbb{R}^m$ when $A$ is $m \times n$.

### `11.2 Column space of matrix` $A$

If $A$ has columns $a_1, a_2, \dots, a_n$, then

$$
C(A) = \{\, x_1a_1 + x_2a_2 + \cdots + x_na_n \;:\; x_1, \dots, x_n \in \mathbb{R} \,\}
$$

Since $Ax$ is exactly such a combination:

$$
C(A) = \{\, Ax : x \in \mathbb{R}^n \,\}
$$

### `11.3 Notation:` $C(A)$

You will also see $\text{Col}(A)$, $\text{range}(A)$, or $\text{im}(A)$ (image). All mean the same thing.

**Why it is a subspace:** if $Ax$ and $Ay$ are in $C(A)$, then $Ax + Ay = A(x+y)$ is too, and $c(Ax) = A(cx)$ is too. Also $A\mathbf{0} = \mathbf{0}$, so the zero vector is included.

### `11.4 Linear combinations of columns and solvability`

The system $Ax = b$ is solvable **if and only if $b$ lies in $C(A)$**. In words: we can solve $Ax = b$ exactly when $b$ is a linear combination of the columns of $A$.

**Example:**

$$
A = \begin{bmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{bmatrix}
$$

Columns: $a_1 = (1,0,1)$ and $a_2 = (0,1,1)$. Then

$$
C(A) = \left\{ x_1\begin{bmatrix} 1 \\ 0 \\ 1 \end{bmatrix} + x_2\begin{bmatrix} 0 \\ 1 \\ 1 \end{bmatrix} \right\}
= \left\{ \begin{bmatrix} x_1 \\ x_2 \\ x_1 + x_2 \end{bmatrix} \right\}
$$

This is the plane $z = x + y$ in $\mathbb{R}^3$.

- Is $b = (2, 3, 5)$ in $C(A)$? Yes, since $5 = 2 + 3$ (take $x_1 = 2$, $x_2 = 3$).
- Is $b = (1, 1, 1)$ in $C(A)$? No, since $1 \ne 1 + 1$. So $Ax = b$ has no solution.

### `11.5 Geometrical interpretation`

The shape of $C(A)$ depends on how many **independent** columns $A$ has (its rank $r$):

| Rank of $A$ (columns in $\mathbb{R}^3$) | $C(A)$ looks like |
|---|---|
| 0 (zero matrix) | Just the origin |
| 1 (all columns are multiples of one vector) | A **line** through the origin |
| 2 | A **plane** through the origin |
| 3 | All of $\mathbb{R}^3$ |

**Examples:**

$$
A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \\ 3 & 6 \end{bmatrix}
\;\Rightarrow\; C(A) = \text{the line through } (1,2,3)
$$

(the second column is twice the first, so only one independent direction exists)

$$
A = I_3 \;\Rightarrow\; C(A) = \mathbb{R}^3
$$

**Connection to invertibility:** a square $n \times n$ matrix is invertible exactly when $C(A) = \mathbb{R}^n$, meaning $Ax = b$ is solvable for every $b$.

**Connection to earlier parts:** since $P$ only reorders rows, the columns of $P$ are the standard basis vectors in some order, so $C(P) = \mathbb{R}^n$. Also, $C(A^T)$ (the **row space** of $A$) is the column space of the transpose, which links Part B to Part C.

---

# `Practice Problems`

**Part A**
1. Write all $3 \times 3$ permutation matrices and verify that $P^TP = I$ for each.
2. Find $P$, $L$, and $U$ for $A = \begin{bmatrix} 0 & 1 & 1 \\ 1 & 2 & 3 \\ 2 & 5 & 4 \end{bmatrix}$.
3. Show that the product of two permutation matrices is a permutation matrix.
4. How many $5 \times 5$ permutation matrices exist?

**Part B**

5. Compute $(AB)^T$ and $B^TA^T$ for $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$, $B = \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$ and confirm they agree.
6. Prove that $A + A^T$ is symmetric for any square matrix $A$.
7. Is $AB$ symmetric when $A$ and $B$ are both symmetric? (Hint: try a counterexample.)

**Part C**

8. Decide whether each set is a subspace of $\mathbb{R}^3$: (a) all $(x,y,z)$ with $x + y + z = 0$; (b) all $(x,y,z)$ with $x + y + z = 1$; (c) all $(x,y,z)$ with $z = 0$.
9. Describe $C(A)$ for $A = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ and for $A = \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix}$.
10. Is $b = (1,2,3)$ in the column space of $\begin{bmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{bmatrix}$? Explain.

---
