## Question

For $u=(2,-1,3)$ and $v=(-1,4,2)$ compute

$$
u+v,\qquad u-v,\qquad 3u-2v.
$$

Then verify that $(u+v)-v=u$, and explain geometrically what adding two vectors means.

## Solution

### 1. Vector Addition and Linear Combinations

Vector addition, subtraction, and scalar multiplication are performed componentwise.

For $u+v$:

$$
u+v = (2+(-1),\,-1+4,\,3+2) = (1,\,3,\,5).
$$

For $u-v$:

$$
u-v = (2-(-1),\,-1-4,\,3-2) = (3,\,-5,\,1).
$$

For $3u-2v$, first scale each vector separately:

$$
\begin{aligned}
3u &= (3\cdot 2,\,3\cdot(-1),\,3\cdot 3) = (6,\,-3,\,9), \\
2v &= (2\cdot(-1),\,2\cdot 4,\,2\cdot 2) = (-2,\,8,\,4).
\end{aligned}
$$

Subtracting $2v$ from $3u$ componentwise gives

$$
3u-2v = (6-(-2),\,-3-8,\,9-4) = (8,\,-11,\,5).
$$

### 2. Verification of $(u+v)-v=u$

Subtracting $v=(-1,4,2)$ from $u+v=(1,3,5)$ yields

$$
(u+v)-v = (1-(-1),\,3-4,\,5-2) = (2,\,-1,\,3) = u.
$$

Thus subtracting $v$ reverses the displacement produced by adding $v$, returning the original vector $u$.

### 3. Geometric Meaning of Vector Addition

Geometrically, a vector represents a directed displacement in space:

- **Triangle (tip-to-tail) rule:** Place the tail of $v$ at the head (tip) of $u$. The sum $u+v$ is the resultant vector pointing from the tail of $u$ to the head of $v$, representing the net displacement after applying $u$ followed by $v$.
- **Parallelogram rule:** When $u$ and $v$ share the same initial point, they form two adjacent sides of a parallelogram, and $u+v$ is the diagonal starting from that common initial point.
