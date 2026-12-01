## Question

Find the equation of the plane containing

$$
(x,y,z)=(1,0,2)+t(1,1,-1)
$$

and the point $P=(0,2,1)$. Check that both the entire line and the point lie in the plane you obtain.

## Solution

### 1. Two Independent Directions in the Plane

Since the line $L:(x,y,z)=(1,0,2)+t(1,1,-1)$ lies in the plane, both its base point $A=(1,0,2)$ (at $t=0$) and its direction vector $v=(1,1,-1)$ belong to the plane.

Because $P=(0,2,1)$ also lies in the plane, the displacement vector from $A$ to $P$ is a second vector lying in the plane:

$$
w = \overrightarrow{AP} = P - A = (0-1,\,2-0,\,1-2) = (-1,\,2,\,-1).
$$

Notice that $v=(1,1,-1)$ and $w=(-1,2,-1)$ are not proportional (since the ratios of the first and second coordinates are $\frac{-1}{1}=-1 \neq \frac{2}{1}=2$), so they are linearly independent and span the plane.

### 2. Normal Vector and Plane Equation

Compute a normal vector $n = v\times w$:

$$
\begin{aligned}
n &= (1\cdot(-1) - (-1)\cdot 2,\; (-1)\cdot(-1) - 1\cdot(-1),\; 1\cdot 2 - 1\cdot(-1)) \\
  &= (-1 + 2,\; 1 + 1,\; 2 + 1) \\
  &= (1,\,2,\,3).
\end{aligned}
$$

Using the normal vector $n=(1,2,3)$ and the point $A=(1,0,2)$:

$$
1(x-1) + 2(y-0) + 3(z-2) = 0,
$$

which simplifies to

$$
x - 1 + 2y + 3z - 6 = 0 \implies x + 2y + 3z = 7.
$$

### 3. Verification on the Point and the Entire Line

- **Check on $P=(0,2,1)$:**

$$
0 + 2(2) + 3(1) = 0 + 4 + 3 = 7.
$$

The point $P$ satisfies the equation.

- **Check on the entire line $(x,y,z)=(1+t,\,t,\,2-t)$:** Substitute the general point on the line into $x+2y+3z$:

$$
(1+t) + 2(t) + 3(2-t) = 1 + t + 2t + 6 - 3t = 7.
$$

The equation evaluates to $7$ identically for every $t\in\mathbb{R}$, confirming that the entire line lies in the plane.

