# `Part A: Vector Spaces and Subspaces`

## `1. Introduction to Vector Spaces`

> **Big Idea:** A vector space is a "closed world" of vectors. No matter how you add vectors or stretch them, you never fall out of that world.

### `1.1 Definition of a vector space`

A **vector space** is a collection of vectors where two operations are always allowed, and always keep you inside the collection:

1. **Adding** any two vectors.
2. **Multiplying** any vector by any number (scalar).

The standard example is $\mathbb{R}^n$. In this guide the scalars are real numbers, so these are *real* vector spaces.

**Why care?** Once you know something is a vector space, you can use *all* of linear algebra on it: combinations, spans, dimension, and more. Vector spaces are the stage on which everything happens.

> **Note for the curious:** vectors do not have to be columns of numbers. Polynomials, matrices, and functions can also form vector spaces, because you can add them and scale them. In this guide we stick to columns of numbers.

### `1.2 Vector addition`

Add **entry by entry**. The vectors must have the same size.

$$
\begin{bmatrix} 1 \\ 4 \end{bmatrix} + \begin{bmatrix} 3 \\ -1 \end{bmatrix} = \begin{bmatrix} 4 \\ 3 \end{bmatrix}
$$

**Picture:** walk along the first arrow, then walk along the second. You end at the sum. (This is called the tip-to-tail or parallelogram rule.)

### `1.3 Scalar multiplication`

A **scalar** is just an ordinary number. Multiply **every** entry by it.

$$
2\begin{bmatrix} 1 \\ 4 \end{bmatrix} = \begin{bmatrix} 2 \\ 8 \end{bmatrix},
\qquad
-1\begin{bmatrix} 1 \\ 4 \end{bmatrix} = \begin{bmatrix} -1 \\ -4 \end{bmatrix},
\qquad
0\begin{bmatrix} 1 \\ 4 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}
$$

**Picture:**
- Scalar $> 1$ stretches the arrow.
- Scalar between $0$ and $1$ shrinks it.
- Negative scalar flips it to point the opposite way.
- Scalar $0$ collapses it to the zero vector.

Notice that all multiples of a single vector lie on **one line through the origin**.

### `1.4 Linear combinations`

A **linear combination** means: scale some vectors, then add them up.

$$
c_1v_1 + c_2v_2 + \cdots + c_kv_k
$$

**Example:** with $v_1 = (1, 0)$ and $v_2 = (1, 1)$, the combination $2v_1 + 3v_2$ is

$$
2\begin{bmatrix} 1 \\ 0 \end{bmatrix} + 3\begin{bmatrix} 1 \\ 1 \end{bmatrix} = \begin{bmatrix} 5 \\ 3 \end{bmatrix}
$$

**Cooking analogy:** the vectors are ingredients, the scalars are how much of each you use, and the combination is the finished dish. The question "which dishes can I make?" becomes "which vectors are linear combinations?", and that is exactly what a **span** answers.

**Span:** the set of *all* linear combinations of some vectors.

| Vectors | Their span |
|---|---|
| One nonzero vector $v$ | A line through the origin |
| Two vectors in $\mathbb{R}^3$ pointing in different directions | A plane through the origin |
| Two vectors in $\mathbb{R}^3$ pointing along the *same* line | Just that line (the second vector adds nothing) |
| $(1,0)$ and $(0,1)$ in $\mathbb{R}^2$ | All of $\mathbb{R}^2$ |

### `1.5 Closure properties`

**Closure** is the formal name for "you cannot escape".

- **Closed under addition:** add any two vectors from the set and the answer is still in the set.
- **Closed under scalar multiplication:** scale any vector from the set and the answer is still in the set.

**Analogy:** think of a house with no exits. Whatever you do inside (add, scale), you stay in the house.

**A set that fails closure:** the first quadrant $\{(x,y): x \ge 0, y \ge 0\}$.

- Adding two vectors from it stays in it (✓ closed under addition).
- But $-1 \times (2, 3) = (-2, -3)$ has negative entries and leaves the quadrant (✗ not closed under scalar multiplication).

**Another failing set:** a circle. $(1,0)$ and $(0,1)$ are on the unit circle but their sum $(1,1)$ is not.

---

## `2. Subspaces`

> **Big Idea:** A subspace is a vector space sitting *inside* a bigger vector space. In $\mathbb{R}^2$ or $\mathbb{R}^3$, subspaces are exactly the lines and planes that pass through the origin (plus the origin alone and the whole space).

### `2.1 Definition of a subspace`

A **subspace** $S$ of a vector space $V$ is a subset of $V$ that is itself a vector space. In practice, you only need to check closure plus the zero vector.

### `2.2 Conditions for a subspace`

**The three-step subspace test:**

| Step | Question to ask | How to check |
|---|---|---|
| 1 | Is $\mathbf{0}$ in the set? | Plug in all zeros. If it fails, **stop: not a subspace**. |
| 2 | Is it closed under addition? | Take two general members $u, v$. Is $u + v$ a member? |
| 3 | Is it closed under scalar multiplication? | Take a general member $v$ and any number $c$. Is $cv$ a member? |

If all three pass, it is a subspace. If any one fails, it is not.

**Tip for proving non-membership:** a *single counterexample* is enough. To prove a set is *not* a subspace, show one specific failure. To prove it *is* a subspace, you must argue for *all* members.

### `2.3 Closure under addition`

**Example (passes):** $S = \{(x, y, z) : x + y + z = 0\}$.

Take two members $u = (u_1, u_2, u_3)$ and $v = (v_1, v_2, v_3)$, so $u_1 + u_2 + u_3 = 0$ and $v_1 + v_2 + v_3 = 0$. Their sum has entry total

$$
(u_1+v_1) + (u_2+v_2) + (u_3+v_3) = 0 + 0 = 0
$$

so $u + v \in S$. ✓

**Example (fails):** $T = \{(x, y) : xy = 0\}$ (the two coordinate axes together). $(1, 0) \in T$ and $(0, 1) \in T$, but $(1,0) + (0,1) = (1,1)$ has $xy = 1 \neq 0$. ✗

### `2.4 Closure under scalar multiplication`

Continuing with $S = \{x + y + z = 0\}$: if $u \in S$ then $cu = (cu_1, cu_2, cu_3)$ has entry total $c(u_1 + u_2 + u_3) = c \cdot 0 = 0$, so $cu \in S$. ✓

Together with the fact that $(0,0,0) \in S$, this shows $S$ is a **subspace** (it is a plane through the origin).

### `2.5 Zero vector and origin`

**Every subspace contains the zero vector.** Here is the one-line reason:

> Take any vector $v$ in the subspace. Closure under scalar multiplication lets you multiply by $0$. So $0\cdot v = \mathbf 0$ must be in the subspace.

Geometrically: **every subspace passes through the origin.** This gives you a quick check:

| Set | Contains origin? | Verdict |
|---|---|---|
| Line $y = 3x$ | Yes ($0 = 3\cdot 0$) | Could be a subspace (it is) |
| Line $y = 3x + 2$ | No ($0 \ne 2$) | **Not** a subspace |
| Plane $x + y + z = 5$ | No | **Not** a subspace |

> **Warning:** containing the origin is *necessary* but *not sufficient*. The two axes together contain the origin but still fail closure.

### `2.6 Examples of subspaces and non-subspaces`

**The complete list of subspaces:**

| Space | All possible subspaces |
|---|---|
| $\mathbb{R}^2$ | The origin $\{\mathbf 0\}$; lines through the origin; $\mathbb{R}^2$ itself |
| $\mathbb{R}^3$ | The origin; lines through the origin; planes through the origin; $\mathbb{R}^3$ itself |

**A rule of thumb that saves time:** a set described by **linear equations with right-hand side zero** (like $x + y + z = 0$ or $x = y = z$) is always a subspace. A right-hand side that is not zero (like $x + y + z = 1$) breaks it.

**Table of examples in $\mathbb{R}^3$:**

| Set | Subspace? | Why |
|---|---|---|
| $\{(x,y,0)\}$ (the $xy$-plane) | Yes | Plane through origin |
| $\{(t, 2t, 3t) : t \in \mathbb{R}\}$ | Yes | Line through origin along $(1,2,3)$ |
| $\{(x,y,z): x = y = z\}$ | Yes | Line through origin along $(1,1,1)$ |
| $\{(x,y,z): x+y+z=1\}$ | No | Misses the origin |
| $\{(x,y,z): z \ge 0\}$ (upper half-space) | No | Scaling by $-1$ leaves it |
| $\{(x,y,z): x^2+y^2+z^2 = 1\}$ (sphere) | No | Misses the origin and not closed |
| $\{(0,0,0)\}$ | Yes | The "zero subspace" |

---

# `Part B: Column Space`

## `3. Column Space of a Matrix`

> **Big Idea:** The column space is the set of *every output* the matrix can produce. It answers: "What vectors $b$ can I reach by choosing different inputs $x$?"

### `3.1 Definition of column space`

Take an $m \times n$ matrix $A$ with columns $a_1, \dots, a_n$. Its **column space** is the set of **all linear combinations of those columns**.

### `3.2 Notation:` $C(A)$

$$
C(A) = \{\, x_1a_1 + x_2a_2 + \cdots + x_na_n \;:\; x_1,\dots,x_n \text{ are any real numbers} \,\}
$$

Other names: $\text{Col}(A)$, $\text{range}(A)$, $\text{im}(A)$.

### `3.3 Span of matrix columns`

The column space *is* the span of the columns:

$$
C(A) = \operatorname{span}\{a_1, a_2, \dots, a_n\}
$$

**Example 1.** $A = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}$. The columns are $(1,0)$ and $(0,1)$. Their combinations give every vector in $\mathbb{R}^2$. So $C(A) = \mathbb{R}^2$.

**Example 2.** $A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$. The second column $(2,4)$ is twice the first $(1,2)$. Every combination is $x_1(1,2) + x_2(2,4) = (x_1 + 2x_2)\,(1,2)$, which is just a multiple of $(1,2)$. So $C(A)$ is the **line** through $(1,2)$, not the whole plane.

The second matrix has two columns but only one *independent* direction. That is the heart of what **rank** means.

### `3.4 Linear combinations of columns`

Recall from Part 0: $Ax = x_1a_1 + x_2a_2 + \cdots + x_na_n$. So

$$
C(A) = \{\, Ax : x \in \mathbb{R}^n \,\}
$$

**Machine analogy:** think of $A$ as a machine. You feed in $x$ and it outputs $Ax$. The column space is the collection of **all possible outputs**.

### 3.5 Column space as a subspace of $\mathbb{R}^m$

**Where does it live?** Each column has $m$ entries (one per row), so $C(A)$ is inside $\mathbb{R}^m$.

| Matrix size | Columns live in | So $C(A)$ is a subspace of |
|---|---|---|
| $2 \times 3$ | $\mathbb{R}^2$ | $\mathbb{R}^2$ |
| $3 \times 2$ | $\mathbb{R}^3$ | $\mathbb{R}^3$ |
| $4 \times 4$ | $\mathbb{R}^4$ | $\mathbb{R}^4$ |

**Why is it a subspace?** We check the three-step test:

1. **Zero:** $A\mathbf 0 = \mathbf 0$, so $\mathbf 0 \in C(A)$. ✓
2. **Addition:** if $b_1 = Ax$ and $b_2 = Ay$, then $b_1 + b_2 = Ax + Ay = A(x + y)$, which is an output. ✓
3. **Scaling:** $c\,b_1 = c\,Ax = A(cx)$, which is an output. ✓

---

## `4. Column Space and Linear Systems`

> **Big Idea:** $Ax = b$ is solvable exactly when $b$ is in the column space. No more, no less.

### 4.1 Understanding $Ax = b$

Here is a typical system:

$$
\begin{aligned} x_1 + 2x_2 &= 3 \\ 2x_1 + 4x_2 &= 6 \end{aligned}
\qquad\Longleftrightarrow\qquad
\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}\begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} 3 \\ 6 \end{bmatrix}
$$

There are two ways to read it:

- **Row picture:** each equation is a line, and we ask where the lines meet.
- **Column picture:** we ask whether $\begin{bmatrix} 3 \\ 6 \end{bmatrix}$ is a combination of the columns $\begin{bmatrix} 1 \\ 2 \end{bmatrix}$ and $\begin{bmatrix} 2 \\ 4 \end{bmatrix}$.

### 4.2 Relationship between the columns of $A$ and the vector $b$

$$
x_1\,a_1 + x_2\,a_2 + \cdots + x_n\,a_n = b
$$

- The columns $a_i$ are your **ingredients**.
- The unknowns $x_i$ are the **amounts** you choose.
- The vector $b$ is the **target** you want to hit.

### 4.3 When does $Ax = b$ have a solution?

$$
\boxed{Ax = b \text{ has a solution} \iff b \in C(A)}
$$

- If $b$ is **in** $C(A)$: at least one solution exists.
- If $b$ is **not in** $C(A)$: **no solution** exists (we call the system *inconsistent*).

**Continuing the example** $A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$ (whose column space is the line through $(1,2)$):

| Target $b$ | On the line through $(1,2)$? | Solvable? | A solution |
|---|---|---|---|
| $(3, 6)$ | Yes ($3\times(1,2)$) | Yes | $x = (3, 0)$, or also $x = (1, 1)$ |
| $(0, 0)$ | Yes | Yes | $x = (0,0)$ |
| $(3, 5)$ | No | **No** | none |

Check $x = (1,1)$: $1\cdot(1,2) + 1\cdot(2,4) = (3, 6)$ ✓. Notice there is more than one solution. Why? Because there is a nonzero nullspace, which we will meet in Part C.

### 4.4 Conditions for consistency

**Method 1: row reduce the augmented matrix $[A \mid b]$.**

- If you ever get a row like $[\,0\ \ 0\ \cdots\ 0 \mid c\,]$ with $c \neq 0$, the system says "$0 = c$", which is impossible. **Inconsistent.**
- Otherwise it is **consistent**.

Try it on $b = (3,5)$:

$$
\left[\begin{array}{cc|c} 1 & 2 & 3 \\ 2 & 4 & 5 \end{array}\right]
\xrightarrow{R_2 - 2R_1}
\left[\begin{array}{cc|c} 1 & 2 & 3 \\ 0 & 0 & -1 \end{array}\right]
$$

The bottom row says $0 = -1$. Impossible, so there is no solution. ✓ (matches the table).

**Method 2: the rank test.** The system is consistent if and only if

$$
\operatorname{rank}(A) = \operatorname{rank}([A \mid b])
$$

In words: tacking $b$ on as an extra column does not add a new independent direction.

**Method 3: special cases.**

- If $C(A) = \mathbb{R}^m$ (for instance $A$ is square and invertible), **every** $b$ works.
- If $b = \mathbf 0$, the system is **always** solvable ($x = \mathbf 0$).

### 4.5 Which vectors $b$ belong to the column space?

To describe the whole column space with an equation, row reduce $[A \mid b]$ with a *symbolic* $b = (b_1, b_2, b_3)$ and read the condition off the zero row.

**Running example (used again in Part C):**

$$
A = \begin{bmatrix} 1 & 1 & 2 \\ 1 & 2 & 3 \\ 1 & 3 & 4 \end{bmatrix}
$$

Columns: $a_1 = (1,1,1)$, $a_2 = (1,2,3)$, $a_3 = (2,3,4)$. Notice $a_3 = a_1 + a_2$.

Row reduce:

$$
\left[\begin{array}{ccc|c} 1 & 1 & 2 & b_1 \\ 1 & 2 & 3 & b_2 \\ 1 & 3 & 4 & b_3 \end{array}\right]
\xrightarrow{R_2 - R_1,\ R_3 - R_1}
\left[\begin{array}{ccc|c} 1 & 1 & 2 & b_1 \\ 0 & 1 & 1 & b_2 - b_1 \\ 0 & 2 & 2 & b_3 - b_1 \end{array}\right]
\xrightarrow{R_3 - 2R_2}
\left[\begin{array}{ccc|c} 1 & 1 & 2 & b_1 \\ 0 & 1 & 1 & b_2 - b_1 \\ 0 & 0 & 0 & b_3 - 2b_2 + b_1 \end{array}\right]
$$

The zero row demands $b_1 - 2b_2 + b_3 = 0$. So:

$$
C(A) = \{\, (b_1, b_2, b_3) : b_1 - 2b_2 + b_3 = 0 \,\}
$$

| Target $b$ | $b_1 - 2b_2 + b_3$ | In $C(A)$? |
|---|---|---|
| $(1, 2, 3)$ | $1 - 4 + 3 = 0$ | Yes |
| $(0, 1, 2)$ | $0 - 2 + 2 = 0$ | Yes |
| $(1, 0, 0)$ | $1$ | No |
| $(1, 1, 1)$ | $1 - 2 + 1 = 0$ | Yes |

---

## 5. Geometrical Interpretation

> **Big Idea:** The column space is always a flat object through the origin: a point, a line, a plane, or a higher-dimensional flat slice. How "big" it is depends on how many independent columns there are.

### 5.1 Column space as a line, plane, or higher-dimensional space

The number of independent columns is the **rank** $r$, and $C(A)$ has dimension $r$.

| Rank $r$ | What $C(A)$ looks like | Intuition |
|---|---|---|
| 0 | A single point (the origin) | All columns are zero; $A$ crushes everything to $\mathbf 0$ |
| 1 | A line through the origin | All columns point along one direction |
| 2 | A plane through the origin | Two independent directions |
| 3 | A 3D space | Three independent directions |
| $r$ | An $r$-dimensional flat subspace | $r$ independent directions |

**Examples in $\mathbb{R}^3$:**

$$
A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \\ 3 & 6 \end{bmatrix}
\quad\Rightarrow\quad
\text{rank } 1,\ C(A) = \text{line through } (1,2,3)
$$

$$
A = \begin{bmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{bmatrix}
\quad\Rightarrow\quad
\text{rank } 2,\ C(A) = \text{plane } z = x + y
$$

$$
A = I_3
\quad\Rightarrow\quad
\text{rank } 3,\ C(A) = \mathbb{R}^3
$$

### 5.2 Column space inside $\mathbb{R}^m$

Because $C(A) \subseteq \mathbb{R}^m$, the rank can never exceed $m$ (the number of rows) or $n$ (the number of columns):

$$
r \le \min(m, n)
$$

- If $r = m$, then $C(A)$ **fills** $\mathbb{R}^m$, and every $b$ is reachable.
- If $r < m$, then $C(A)$ is a thin slice of $\mathbb{R}^m$. A random $b$ will almost certainly miss it.

**Intuition:** a plane inside 3D space is infinitely thin. If you throw a dart at 3D space, the chance of hitting a specific plane is essentially zero. That is why a $3 \times 2$ matrix can only solve $Ax = b$ for the *special* $b$'s that lie on its column-space plane.

### 5.3 Understanding the dimension of the column space

**How to find $\dim C(A)$ and a basis:**

1. Row reduce $A$ to echelon form.
2. Find the **pivot columns**.
3. The number of pivot columns is the rank $r = \dim C(A)$.
4. The **original** columns of $A$ in those positions form a basis for $C(A)$.

> **Common trap:** take the pivot columns from the *original* $A$, **not** from the reduced matrix. Row operations change the column space, so the reduced columns generally do *not* span $C(A)$.

**Example:** for the running matrix, the echelon form is

$$
U = \begin{bmatrix} 1 & 1 & 2 \\ 0 & 1 & 1 \\ 0 & 0 & 0 \end{bmatrix}
$$

Pivots in columns 1 and 2, so $r = 2$ and a basis for $C(A)$ is $\{(1,1,1),\ (1,2,3)\}$ (the first two columns of the **original** $A$). Column 3 is redundant, matching $a_3 = a_1 + a_2$.

---

# Part C: Nullspace

## 6. Nullspace of a Matrix

> **Big Idea:** The nullspace is the set of all inputs that the matrix *erases* (sends to zero). While the column space is about outputs, the nullspace is about inputs.

### 6.1 Definition of nullspace

The **nullspace** of $A$ is the set of all vectors $x$ such that $Ax = \mathbf{0}$.

### 6.2 Notation: $N(A)$

$$
N(A) = \{\, x \in \mathbb{R}^n : Ax = \mathbf 0 \,\}
$$

Also written $\text{Null}(A)$ or $\ker(A)$ ("kernel").

### 6.3 Solutions of $Ax = 0$

The nullspace is exactly the solution set of the **homogeneous system** $Ax = \mathbf 0$ ("homogeneous" = right-hand side all zeros).

**Column interpretation:** a vector $x$ is in $N(A)$ when the combination $x_1a_1 + \cdots + x_na_n$ equals zero. So the nullspace lists **every way the columns cancel each other out**.

**Example:** for the running matrix, $a_1 + a_2 - a_3 = (1,1,1) + (1,2,3) - (2,3,4) = (0,0,0)$. So the weights $x = (1, 1, -1)$ give zero, which means $(1,1,-1) \in N(A)$.

**Two extremes to remember:**

| Case | Nullspace | Meaning |
|---|---|---|
| Columns are **independent** (no column is a combination of the others) | Only $\{\mathbf 0\}$ | The only way to cancel is to use all zero weights |
| Columns are **dependent** (some redundancy) | Contains nonzero vectors | There are nontrivial ways to cancel |

### 6.4 Nullspace as a subspace of $\mathbb{R}^n$

**Where does it live?** The input $x$ has one entry per *column*, so $x \in \mathbb{R}^n$. Hence $N(A) \subseteq \mathbb{R}^n$.

| Matrix size | $x$ lives in | So $N(A)$ is a subspace of |
|---|---|---|
| $2 \times 3$ | $\mathbb{R}^3$ | $\mathbb{R}^3$ |
| $3 \times 2$ | $\mathbb{R}^2$ | $\mathbb{R}^2$ |
| $4 \times 4$ | $\mathbb{R}^4$ | $\mathbb{R}^4$ |

Notice this is the **opposite** pattern from the column space, which lives in $\mathbb{R}^m$.

### 6.5 Difference between column space and nullspace

| | Column space $C(A)$ | Nullspace $N(A)$ |
|---|---|---|
| Question it answers | "What can $A$ **produce**?" | "What does $A$ **erase**?" |
| Lives in | $\mathbb{R}^m$ (outputs) | $\mathbb{R}^n$ (inputs) |
| Vectors are called | $b$ | $x$ |
| How to describe | Span of the columns | Solutions of $Ax = \mathbf 0$ |
| Dimension | $r$ (number of pivots) | $n - r$ (number of free variables) |
| Contains $\mathbf 0$? | Always | Always |

**Machine analogy continued:** picture $A$ as a machine taking inputs in $\mathbb{R}^n$ to outputs in $\mathbb{R}^m$.

- The **column space** is the set of everything the machine can output.
- The **nullspace** is the set of inputs that come out as nothing (zero).

---

## 7. Finding the Nullspace

> **Big Idea:** To find $N(A)$, row reduce, label free variables, and solve for the pivot variables in terms of the free ones. Each free variable contributes one "special solution", and together they span the nullspace.

### 7.1 Solving homogeneous equations

Since $x = \mathbf 0$ always works, the homogeneous system $Ax = \mathbf 0$ is **never inconsistent**. The only question is whether there are *other* solutions.

**The recipe:**

1. **Row reduce** $A$ to echelon form $U$ (or RREF). Row operations do not change the nullspace. You do not need to track the right-hand side, since it stays zero.
2. **Mark** pivot columns and free columns.
3. **Assign a parameter** (like $s$, $t$) to each free variable.
4. **Back substitute** to solve for each pivot variable.
5. **Factor** the answer into parameter × vector pieces. Those vectors are the **special solutions**, and they span $N(A)$.

### 7.2 Finding solutions of $Ax = 0$

**Example 1: only the zero solution.**

$$
A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}
\to
\begin{bmatrix} 1 & 2 \\ 0 & -2 \end{bmatrix}
$$

Two pivots, no free columns. The second equation gives $-2x_2 = 0$, so $x_2 = 0$; then $x_1 = 0$. So $N(A) = \{\mathbf 0\}$. This matches: the columns $(1,3)$ and $(2,4)$ are independent.

**Example 2: one free variable (the running matrix).**

$$
A = \begin{bmatrix} 1 & 1 & 2 \\ 1 & 2 & 3 \\ 1 & 3 & 4 \end{bmatrix}
\to
U = \begin{bmatrix} 1 & 1 & 2 \\ 0 & 1 & 1 \\ 0 & 0 & 0 \end{bmatrix}
$$

The echelon form says

$$
x_1 + x_2 + 2x_3 = 0,\qquad x_2 + x_3 = 0
$$

### 7.3 Free variables

- **Pivot variables** correspond to pivot columns. They are *determined* by the other variables. Here: $x_1, x_2$.
- **Free variables** correspond to columns *without* a pivot. They can be *any* number. Here: $x_3$.

$$
\text{number of free variables} = n - r
$$

**Why free?** The third column is redundant ($a_3 = a_1 + a_2$). Because of that redundancy, you can pick $x_3$ freely and then adjust $x_1, x_2$ to cancel.

### 7.4 Expressing solutions using parameters

Set the free variable to a parameter: $x_3 = t$. Back substitute from the bottom equation upward.

- From $x_2 + x_3 = 0$: $x_2 = -t$.
- From $x_1 + x_2 + 2x_3 = 0$: $x_1 = -x_2 - 2x_3 = t - 2t = -t$.

So every solution looks like

$$
x = \begin{bmatrix} -t \\ -t \\ t \end{bmatrix}, \quad t \in \mathbb{R}
$$

### 7.5 Writing the nullspace as a linear combination

Pull the parameter out:

$$
x = t\begin{bmatrix} -1 \\ -1 \\ 1 \end{bmatrix}
\quad\Longrightarrow\quad
N(A) = \operatorname{span}\left\{\begin{bmatrix} -1 \\ -1 \\ 1 \end{bmatrix}\right\}
$$

That is a **line** through the origin in $\mathbb{R}^3$. The vector $(-1,-1,1)$ is the **special solution**.

**Check by multiplication:**

$$
A\begin{bmatrix} -1 \\ -1 \\ 1 \end{bmatrix} = \begin{bmatrix} -1 - 1 + 2 \\ -1 - 2 + 3 \\ -1 - 3 + 4 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix} \checkmark
$$

---

### More worked examples (two free variables)

**Example 3.** A $2 \times 4$ matrix:

$$
A = \begin{bmatrix} 1 & 2 & 2 & 4 \\ 3 & 8 & 6 & 16 \end{bmatrix}
\xrightarrow{R_2 - 3R_1}
\begin{bmatrix} 1 & 2 & 2 & 4 \\ 0 & 2 & 0 & 4 \end{bmatrix}
$$

- Pivot columns: 1 and 2. So $r = 2$.
- Free columns: 3 and 4. Set $x_3 = s$, $x_4 = t$. Number of free variables $= n - r = 4 - 2 = 2$.
- Row 2: $2x_2 + 4x_4 = 0 \Rightarrow x_2 = -2t$.
- Row 1: $x_1 + 2x_2 + 2x_3 + 4x_4 = 0 \Rightarrow x_1 = -2(-2t) - 2s - 4t = -2s$.

$$
x = \begin{bmatrix} -2s \\ -2t \\ s \\ t \end{bmatrix}
= s\begin{bmatrix} -2 \\ 0 \\ 1 \\ 0 \end{bmatrix} + t\begin{bmatrix} 0 \\ -2 \\ 0 \\ 1 \end{bmatrix}
$$

$N(A)$ is a **plane** (2-dimensional) inside $\mathbb{R}^4$.

> **Shortcut for special solutions:** choose one free variable equal to $1$ and the others equal to $0$, then solve for the pivot variables. Repeat for each free variable. For Example 3: first $(x_3, x_4) = (1, 0)$ gives $(-2, 0, 1, 0)$; then $(x_3, x_4) = (0, 1)$ gives $(0, -2, 0, 1)$.

**Example 4.** A wide, short matrix:

$$
A = \begin{bmatrix} 1 & 2 & 3 \\ 2 & 4 & 6 \end{bmatrix}
\xrightarrow{R_2 - 2R_1}
\begin{bmatrix} 1 & 2 & 3 \\ 0 & 0 & 0 \end{bmatrix}
$$

One pivot (column 1), so $r = 1$. Free variables: $x_2 = s$, $x_3 = t$. The single equation is $x_1 + 2x_2 + 3x_3 = 0$, so $x_1 = -2s - 3t$:

$$
x = s\begin{bmatrix} -2 \\ 1 \\ 0 \end{bmatrix} + t\begin{bmatrix} -3 \\ 0 \\ 1 \end{bmatrix}
$$

$N(A)$ is a **plane** in $\mathbb{R}^3$ (the plane $x_1 + 2x_2 + 3x_3 = 0$).

---

## 8. Properties of Nullspace

> **Big Idea:** The nullspace passes the subspace test for a simple reason: multiplication by $A$ respects addition and scaling. If $A$ kills two vectors, it kills any combination of them.

### 8.1 Zero vector always belongs to the nullspace

$A\mathbf 0 = \mathbf 0$ for every matrix $A$. So $N(A)$ is never empty and always contains the origin.

### 8.2 Closure under addition

Suppose $Ax = \mathbf 0$ and $Ay = \mathbf 0$. Then

$$
A(x + y) = Ax + Ay = \mathbf 0 + \mathbf 0 = \mathbf 0
$$

so $x + y \in N(A)$.

### 8.3 Closure under scalar multiplication

Suppose $Ax = \mathbf 0$ and $c$ is any number. Then

$$
A(cx) = c\,(Ax) = c\,\mathbf 0 = \mathbf 0
$$

so $cx \in N(A)$.

> **Combined:** if $x, y \in N(A)$, then any combination $c\,x + d\,y \in N(A)$. For example $3x - 5y$ is guaranteed to be in $N(A)$.

### 8.4 Nullspace as a line, plane, or higher-dimensional subspace

The dimension of $N(A)$ is $n - r$:

| $n - r$ (free variables) | Shape of $N(A)$ |
|---|---|
| 0 | Just the origin: columns are independent |
| 1 | A **line** through the origin in $\mathbb{R}^n$ |
| 2 | A **plane** through the origin in $\mathbb{R}^n$ |
| $k$ | A $k$-dimensional subspace of $\mathbb{R}^n$ |

**Useful facts:**

- **Invertible square matrix:** $N(A) = \{\mathbf 0\}$ (no free variables).
- **More columns than rows ($n > m$):** since $r \le m < n$, there is at least one free variable, so $N(A)$ contains **nonzero** vectors.
- **Rank-nullity theorem (preview):**

$$
\underbrace{\dim C(A)}_{r} + \underbrace{\dim N(A)}_{n-r} = n
$$

  Intuition: of the $n$ input directions, $r$ get mapped to genuinely different outputs, and the other $n - r$ get squashed to zero.

- **Nullspace explains non-unique solutions.** If $Ax = b$ has one solution $x_p$ (a "particular solution"), then *all* solutions are

$$
x = x_p + x_n, \qquad x_n \in N(A)
$$

  You can add any nullspace vector without changing the output, since $A(x_p + x_n) = b + \mathbf 0 = b$.

**Worked example.** Continue from Section 4.3: $A = \begin{bmatrix} 1&2\\2&4 \end{bmatrix}$, $b = (3,6)$. A particular solution is $x_p = (3, 0)$. The nullspace: $x_1 + 2x_2 = 0 \Rightarrow x = t(-2, 1)$. So all solutions are

$$
x = \begin{bmatrix} 3 \\ 0 \end{bmatrix} + t\begin{bmatrix} -2 \\ 1 \end{bmatrix}
$$

With $t = 2$ you get $(-1, 2)$; check: $-1\cdot(1,2) + 2\cdot(2,4) = (3, 6)$ ✓. Every value of $t$ works. This is a whole **line of solutions**, but it is **not** a subspace (it does not pass through the origin). It is the nullspace line *shifted* by $x_p$.

---

# Putting It All Together

## One matrix, two subspaces

Every $m \times n$ matrix $A$ automatically defines:

| | Lives in | Dimension | Found by |
|---|---|---|---|
| $C(A)$ | $\mathbb{R}^m$ | $r$ | Pivot columns of the **original** $A$ |
| $N(A)$ | $\mathbb{R}^n$ | $n - r$ | Special solutions from free variables |

**Running example** $A = \begin{bmatrix} 1&1&2\\1&2&3\\1&3&4 \end{bmatrix}$, $m = n = 3$, $r = 2$:

| | Column space | Nullspace |
|---|---|---|
| Description | Plane $b_1 - 2b_2 + b_3 = 0$ | Line through $(-1,-1,1)$ |
| Dimension | 2 | 1 |
| Basis | $(1,1,1),\ (1,2,3)$ | $(-1,-1,1)$ |
| Check | $2 + 1 = 3 = n$ ✓ | |

## Decision guide

```mermaid
flowchart TD
    Q[What are you asked?] --> A{Is this set a subspace?}
    Q --> B{Can Ax = b be solved?}
    Q --> C{Find the nullspace}
    A --> A1[Check: contains 0? closed under +? closed under scalar *?]
    B --> B1[Row reduce the augmented matrix A | b]
    B1 --> B2{Any row 0 0 ... 0 | nonzero?}
    B2 -- Yes --> B3[No solution: b not in C of A]
    B2 -- No --> B4[Solvable: b is in C of A]
    C --> C1[Row reduce A]
    C1 --> C2[Find pivot and free variables]
    C2 --> C3[Solve for pivot variables in terms of free ones]
    C3 --> C4[Write as combination of special solutions]
```

---

# Common Mistakes to Avoid

| Mistake | Correction |
|---|---|
| Thinking $C(A) \subseteq \mathbb{R}^n$ | $C(A)$ lives in $\mathbb{R}^m$ (rows). $N(A)$ lives in $\mathbb{R}^n$ (columns). |
| Taking basis vectors for $C(A)$ from the reduced matrix | Use the **original** columns that sit in the pivot positions. |
| Believing a set is a subspace because it contains $\mathbf 0$ | Containing $\mathbf 0$ is necessary, not sufficient. Check both closures. |
| Calling a line like $y = 2x + 1$ a subspace | It misses the origin, so it is not a subspace. |
| Forgetting that the solution set of $Ax = b$ ($b\neq 0$) is **not** a subspace | It is a shifted copy of $N(A)$ and misses the origin. |
| Thinking the nullspace could be empty | It always contains $\mathbf 0$. |
| Counting free variables as pivot columns (or vice versa) | Pivot columns have a pivot; free columns do not. Free variables $= n - r$. |
| Mixing up "rank" with "number of columns" | Rank counts only the **independent** columns (pivots). |
| Treating row operations as preserving the column space | Row operations preserve the **nullspace**, but they generally **change** the column space. |
| Proving a set is not a subspace with a vague argument | Give one explicit counterexample, with actual numbers. |

---

# Frequently Asked Questions

**Q1. Why do we care about subspaces at all?**
Because they describe all the solutions and all the outputs of a linear system in a structured way. Instead of listing infinitely many vectors, we describe a subspace with a few basis vectors.

**Q2. Is the zero vector the same as the number zero?**
No. The number $0$ is a scalar. The zero vector $\mathbf 0$ is a vector with every entry zero. In $\mathbb{R}^3$ it is $(0,0,0)$.

**Q3. Is $\mathbb{R}^2$ a subspace of $\mathbb{R}^3$?**
Strictly, no. Vectors in $\mathbb{R}^2$ have 2 entries, and those in $\mathbb{R}^3$ have 3. But the *plane* $\{(x, y, 0)\}$ inside $\mathbb{R}^3$ looks just like $\mathbb{R}^2$, and that plane is a subspace.

**Q4. Can two different matrices have the same column space?**
Yes. For example $A = \begin{bmatrix} 1 \\ 2 \end{bmatrix}$ and $B = \begin{bmatrix} 2 \\ 4 \end{bmatrix}$ both have the line through $(1,2)$ as their column space.

**Q5. Does row reduction change the column space?**
Yes, in general. It changes the column space but keeps the *relationships* between columns (which columns are pivots). That is why we read off pivot positions from the reduced form but take the actual vectors from the original matrix.

**Q6. If the nullspace is only $\{\mathbf 0\}$, what does that tell me?**
The columns are linearly independent, there are no free variables, and $Ax = b$ has **at most one** solution for any $b$.

**Q7. If $C(A) = \mathbb{R}^m$, what does that tell me?**
Every $b$ is reachable, so $Ax = b$ has **at least one** solution for every $b$.

**Q8. What happens if both are best-case (square matrix with $C(A) = \mathbb{R}^n$ and $N(A) = \{\mathbf 0\}$)?**
Then $A$ is invertible, and $Ax = b$ has **exactly one** solution for every $b$.

**Q9. Why is it called the "null" space?**
"Null" means zero. It is the set of inputs that produce a null (zero) output.

**Q10. Can the column space and nullspace be the same subspace?**
For a non-square matrix they live in different spaces, so no. For a square matrix they can sometimes coincide (for example $A = \begin{bmatrix} 0&1\\0&0 \end{bmatrix}$ has $C(A) = N(A) = $ the $x$-axis), but this is special.

---

# Practice Problems

**Part A: Subspaces**

1. Decide which of these are subspaces of $\mathbb{R}^3$, and justify each: (a) $\{x+y+z=0\}$; (b) $\{x+y+z=1\}$; (c) $\{z=0\}$; (d) $\{x=y=z\}$; (e) $\{x\ge 0\}$.
2. Explain why a line that does not pass through the origin cannot be a subspace.
3. Is the set of all vectors $(x, y)$ with $y = x^2$ a subspace of $\mathbb{R}^2$?

**Part B: Column space**

4. For $A = \begin{bmatrix} 1&2\\2&4\\3&6 \end{bmatrix}$, describe $C(A)$ geometrically. Is $b = (2,4,6)$ in $C(A)$? Is $b = (1,0,0)$?
5. Find the condition on $(b_1, b_2, b_3)$ for $Ax = b$ to be solvable when $A = \begin{bmatrix} 1&0\\0&1\\1&1 \end{bmatrix}$.
6. What is $C(A)$ if $A$ is a $3\times3$ invertible matrix?
7. Find the rank of $A = \begin{bmatrix} 1&2&3\\2&4&7\\1&2&4 \end{bmatrix}$ and a basis for $C(A)$.

**Part C: Nullspace**

8. Find $N(A)$ for $A = \begin{bmatrix} 1&2&3\\2&4&6 \end{bmatrix}$. State its dimension and describe it geometrically.
9. Find special solutions for $A = \begin{bmatrix} 1&1&1&1\\0&1&2&3 \end{bmatrix}$ and write $N(A)$ as a span.
10. Prove: if $x, y \in N(A)$, then $3x - 5y \in N(A)$.
11. Why must a $2 \times 5$ matrix have a nonzero vector in its nullspace?
12. For the running matrix $A = \begin{bmatrix} 1&1&2\\1&2&3\\1&3&4 \end{bmatrix}$, decide whether $x = (1,1,1)$ and $x = (2,2,-2)$ are in $N(A)$.

**Challenge**

13. A $4 \times 6$ matrix has rank 3. State $\dim C(A)$, $\dim N(A)$, and which space each lives in.

---
