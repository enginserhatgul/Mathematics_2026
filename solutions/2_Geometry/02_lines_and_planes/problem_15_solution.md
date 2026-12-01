## Question

Let

$$
L:p+tv,\qquad \Pi:n\cdot x=d.
$$

State the conditions distinguishing the three cases: one intersection point, parallel with no common points, and the line contained in the plane. Then illustrate each case with your own simple numerical example.

## Solution

### 1. General Algebraic Criterion

Assuming $v\neq 0$ and $n\neq 0$, substitute $x = p + tv$ into the plane equation $n\cdot x = d$:

$$
n\cdot(p + tv) = d \implies (n\cdot v)t = d - n\cdot p.
$$

The number of solutions for $t\in\mathbb{R}$ classifies the relative position of $L$ and $\Pi$ completely:

1. **One intersection point:**

$$
n\cdot v \neq 0.
$$

Because the coefficient of $t$ is nonzero, the equation has the unique solution $t = \frac{d - n\cdot p}{n\cdot v}$. Geometrically, $v$ is not orthogonal to the normal $n$, so the line crosses the plane transversely at one point.

2. **Parallel with no common points (strictly parallel):**

$$
n\cdot v = 0, \qquad n\cdot p \neq d.
$$

The equation becomes $0\cdot t = d - n\cdot p \neq 0$, which has no solution. Geometrically, the line's direction is parallel to the plane ($v\perp n$), while its base point $p$ does not lie in the plane.

3. **Line contained in the plane:**

$$
n\cdot v = 0, \qquad n\cdot p = d.
$$

The equation reduces to $0\cdot t = 0$, which holds for every $t\in\mathbb{R}$. Geometrically, the line starts at a point $p$ on the plane and moves along a direction parallel to the plane, so every point of $L$ lies in $\Pi$.

### 2. Simple Numerical Examples

**Case 1 (One intersection point):** Let $L: (0,0,0) + t(0,0,1)$ and $\Pi: z = 2$, so $p=(0,0,0)$, $v=(0,0,1)$, $n=(0,0,1)$, and $d=2$.

$$
n\cdot v = (0,0,1)\cdot(0,0,1) = 1 \neq 0.
$$

Solving $1\cdot t = 2 - 0$ yields $t=2$, giving the unique intersection point $(0,0,2)$.

**Case 2 (Strictly parallel, no common points):** Let $L: (0,0,1) + t(1,0,0)$ and $\Pi: z = 0$, so $p=(0,0,1)$, $v=(1,0,0)$, $n=(0,0,1)$, and $d=0$.

$$
n\cdot v = (0,0,1)\cdot(1,0,0) = 0, \qquad n\cdot p = (0,0,1)\cdot(0,0,1) = 1 \neq 0 = d.
$$

Every point on $L$ has $z=1 \neq 0$, so $L$ and $\Pi$ are disjoint and parallel.

**Case 3 (Line contained in the plane):** Let $L: (1,0,0) + t(1,-1,0)$ and $\Pi: x+y+z=1$, so $p=(1,0,0)$, $v=(1,-1,0)$, $n=(1,1,1)$, and $d=1$.

$$
n\cdot v = 1(1) + 1(-1) + 1(0) = 0, \qquad n\cdot p = 1(1) + 1(0) + 1(0) = 1 = d.
$$

For every $t\in\mathbb{R}$, the point $(1+t,\,-t,\,0)$ satisfies $(1+t)+(-t)+0 = 1$, so $L\subset\Pi$.
