## Question

Given

$$
A=(0,0,0),\qquad B=(1,2,0),\qquad C=(0,1,1),\qquad D=(2,5,1).
$$

1. Construct $\overrightarrow{AB}$ and $\overrightarrow{AC}$.
2. Find $n=\overrightarrow{AB}\times\overrightarrow{AC}$.
3. Construct $\overrightarrow{AD}$ and check whether $\overrightarrow{AD}\cdot n=0$.
4. Based on this, decide whether $D$ lies in the plane determined by $A,B,C$, and justify the criterion.

## Solution

### 1. Construction of $\overrightarrow{AB}$ and $\overrightarrow{AC}$

Since $A=(0,0,0)$, subtracting $A$ gives:

$$
\begin{aligned}
\overrightarrow{AB} &= B - A = (1,\,2,\,0), \\
\overrightarrow{AC} &= C - A = (0,\,1,\,1).
\end{aligned}
$$

### 2. Normal Vector $n = \overrightarrow{AB}\times\overrightarrow{AC}$

Compute the cross product:

$$
\begin{aligned}
n = \overrightarrow{AB}\times\overrightarrow{AC}
&= (2\cdot 1 - 0\cdot 1,\; 0\cdot 0 - 1\cdot 1,\; 1\cdot 1 - 2\cdot 0) \\
&= (2,\,-1,\,1).
\end{aligned}
$$

Since $n\neq (0,0,0)$, the points $A,B,C$ are non-collinear and uniquely determine a plane with normal vector $n=(2,-1,1)$.

### 3. Construction of $\overrightarrow{AD}$ and Scalar Triple-Product Check

Construct $\overrightarrow{AD}$:

$$
\overrightarrow{AD} = D - A = (2,\,5,\,1).
$$

Compute the dot product $\overrightarrow{AD}\cdot n$:

$$
\overrightarrow{AD}\cdot n = 2\cdot 2 + 5\cdot(-1) + 1\cdot 1 = 4 - 5 + 1 = 0.
$$

### 4. Conclusion and Geometric Justification

Because $\overrightarrow{AD}\cdot n = 0$, the point $D$ **lies in the plane** determined by $A$, $B$, and $C$ (all four points are coplanar).

**Justification of the criterion:** The plane through $A,B,C$ consists of all points $X$ in $\mathbb{R}^3$ whose displacement vector $\overrightarrow{AX}$ from $A$ is orthogonal to the normal vector $n$, i.e., $\overrightarrow{AX}\cdot n = 0$. Equivalently, the scalar triple product $\overrightarrow{AD}\cdot(\overrightarrow{AB}\times\overrightarrow{AC})$ equals the signed volume of the parallelepiped spanned by $\overrightarrow{AB}$, $\overrightarrow{AC}$, and $\overrightarrow{AD}$; this volume is $0$ if and only if the three vectors lie in the same plane.
