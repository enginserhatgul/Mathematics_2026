## Question

Given

$$
L:(x,y,z)=(2,-1,3)+t(1,2,-2).
$$

State a point on the line and its direction vector, check whether $P=(4,3,-1)$ lies on $L$, and find the point corresponding to $t=-1$.

## Solution

### 1. Base Point and Direction Vector

Comparing $L:(x,y,z)=(2,-1,3)+t(1,2,-2)$ with the standard parametric form $X = P_0 + tv$:

- **Point on the line (corresponding to $t=0$):** $P_0 = (2,-1,3)$.
- **Direction vector:** $v = (1,2,-2)$.

### 2. Checking Whether $P=(4,3,-1)$ Lies on $L$

A point $P=(4,3,-1)$ lies on $L$ if and only if there exists a single parameter value $t\in\mathbb{R}$ satisfying all three coordinate equations simultaneously:

$$
\begin{cases}
2 + t = 4, \\
-1 + 2t = 3, \\
3 - 2t = -1.
\end{cases}
$$

Solve each equation for $t$:

- First equation: $t = 4 - 2 = 2$.
- Second equation: $2t = 3 + 1 = 4 \implies t = 2$.
- Third equation: $-2t = -1 - 3 = -4 \implies t = 2$.

Since all three coordinates yield the same parameter value $t=2$, the point $P=(4,3,-1)$ **lies on $L$**.

### 3. Point Corresponding to $t=-1$

Substitute $t=-1$ into the equation of $L$:

$$
(x,y,z) = (2,-1,3) + (-1)(1,2,-2) = (2-1,\,-1-2,\,3+2) = (1,-3,5).
$$

Thus the point corresponding to $t=-1$ is $(1,-3,5)$.

