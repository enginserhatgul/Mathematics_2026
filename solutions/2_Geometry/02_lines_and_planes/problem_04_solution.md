## Question

Find the equation of the plane through

$$
A=(1,0,0),\quad B=(0,1,0),\quad C=(0,0,1).
$$

First construct two vectors lying in the plane, and then use the cross product. Check the resulting equation on all three points.

## Solution

### 1. Two Vectors Lying in the Plane

Construct two displacement vectors starting from $A=(1,0,0)$:

$$
\begin{aligned}
\overrightarrow{AB} &= B - A = (0-1,\,1-0,\,0-0) = (-1,\,1,\,0), \\
\overrightarrow{AC} &= C - A = (0-1,\,0-0,\,1-0) = (-1,\,0,\,1).
\end{aligned}
$$

### 2. Normal Vector via the Cross Product

Since both $\overrightarrow{AB}$ and $\overrightarrow{AC}$ lie in the plane, their cross product gives a normal vector $n$:

$$
\begin{aligned}
n = \overrightarrow{AB}\times\overrightarrow{AC}
&= (1\cdot 1 - 0\cdot 0,\; 0\cdot(-1) - (-1)\cdot 1,\; (-1)\cdot 0 - 1\cdot(-1)) \\
&= (1,\,1,\,1).
\end{aligned}
$$

Since $n\neq(0,0,0)$, the three points are non-collinear and determine a unique plane.

### 3. Equation of the Plane

Using the normal vector $n=(1,1,1)$ and the point $A=(1,0,0)$:

$$
1(x-1) + 1(y-0) + 1(z-0) = 0,
$$

which simplifies to

$$
x + y + z = 1.
$$

Equivalently, in general form, $x + y + z - 1 = 0$.

### 4. Verification on All Three Points

Substitute each given point into $x + y + z = 1$:

- **At $A=(1,0,0)$:** $1 + 0 + 0 = 1$ (satisfied).
- **At $B=(0,1,0)$:** $0 + 1 + 0 = 1$ (satisfied).
- **At $C=(0,0,1)$:** $0 + 0 + 1 = 1$ (satisfied).
