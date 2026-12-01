## Question

Given $A=(1,0,2)$, $B=(2,1,0)$, and $C=(0,3,1)$. Construct two vectors lying in the plane, find a vector perpendicular to both, and check the perpendicularity using dot products.

## Solution

### 1. Two Vectors Lying in the Plane

Using $A=(1,0,2)$ as the common initial point, form $\overrightarrow{AB}$ and $\overrightarrow{AC}$:

$$
\begin{aligned}
\overrightarrow{AB} &= B - A = (2-1,\,1-0,\,0-2) = (1,\,1,\,-2), \\
\overrightarrow{AC} &= C - A = (0-1,\,3-0,\,1-2) = (-1,\,3,\,-1).
\end{aligned}
$$

Since $\overrightarrow{AB}$ and $\overrightarrow{AC}$ are not scalar multiples of one another, they span the plane through $A,B,C$.

### 2. Vector Perpendicular to Both (Normal Vector)

Compute the cross product $n = \overrightarrow{AB}\times\overrightarrow{AC}$:

$$
\begin{aligned}
n &= (1\cdot(-1) - (-2)\cdot 3,\; (-2)\cdot(-1) - 1\cdot(-1),\; 1\cdot 3 - 1\cdot(-1)) \\
  &= (-1 + 6,\; 2 + 1,\; 3 + 1) \\
  &= (5,\,3,\,4).
\end{aligned}
$$

Thus $n=(5,3,4)$ is a normal vector to the plane determined by $A$, $B$, and $C$.

### 3. Verification Using Dot Products

Check orthogonality against both spanning vectors:

$$
\begin{aligned}
n\cdot\overrightarrow{AB} &= 5\cdot 1 + 3\cdot 1 + 4\cdot(-2) = 5 + 3 - 8 = 0, \\
n\cdot\overrightarrow{AC} &= 5\cdot(-1) + 3\cdot 3 + 4\cdot(-1) = -5 + 9 - 4 = 0.
\end{aligned}
$$

Both dot products vanish, confirming that $n=(5,3,4)$ is perpendicular to both $\overrightarrow{AB}$ and $\overrightarrow{AC}$, and hence orthogonal to every vector lying in the plane.
