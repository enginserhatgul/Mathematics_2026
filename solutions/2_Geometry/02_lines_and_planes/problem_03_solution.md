## Question

Find the equation of the plane through $P=(1,-2,3)$ and perpendicular to $n=(2,1,-1)$. Check the result by substituting the point $P$ and explain the role of the normal vector.

## Solution

### 1. Equation of the Plane

A point $X=(x,y,z)$ lies on the plane through $P=(1,-2,3)$ with normal vector $n=(2,1,-1)$ if and only if the displacement vector $\overrightarrow{PX} = X - P$ is orthogonal to $n$:

$$
n\cdot(X - P) = 0.
$$

Substituting the coordinates gives

$$
2(x-1) + 1(y-(-2)) + (-1)(z-3) = 0.
$$

Expand and simplify:

$$
\begin{aligned}
2(x-1) + (y+2) - (z-3) &= 0 \\
2x - 2 + y + 2 - z + 3 &= 0 \\
2x + y - z + 3 &= 0.
\end{aligned}
$$

Equivalently, the equation of the plane is

$$
2x + y - z = -3.
$$

### 2. Verification by Substituting $P=(1,-2,3)$

Substitute $x=1$, $y=-2$, and $z=3$ into the equation $2x+y-z+3=0$:

$$
2(1) + (-2) - 3 + 3 = 2 - 2 - 3 + 3 = 0.
$$

The identity holds, confirming that $P$ lies on the plane.

### 3. Role of the Normal Vector

The normal vector $n=(2,1,-1)$ uniquely determines the **spatial orientation (tilt)** of the plane: every vector lying parallel to the plane must be perpendicular to $n$. Algebraically, the components of $n=(A,B,C)$ appear directly as the coefficients of $x,y,z$ in the general equation $Ax+By+Cz+D=0$, while the point $P$ fixes the constant $D$ (translating the plane to the required position along the normal direction).

