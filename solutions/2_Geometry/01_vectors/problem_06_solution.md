## Question

Find the projection of $u=(4,2)$ onto the direction $v=(1,1)$. Then compute

$$
r=u-\mathrm{proj}_v\,u
$$

and verify that $r\cdot v=0$. Explain this result geometrically.

## Solution

### 1. Orthogonal Projection onto $v$

Compute the required dot products for $u=(4,2)$ and $v=(1,1)$:

$$
\begin{aligned}
u\cdot v &= 4\cdot 1 + 2\cdot 1 = 6, \\
v\cdot v &= 1^2 + 1^2 = 2.
\end{aligned}
$$

Using the vector projection formula:

$$
\mathrm{proj}_v\,u = \frac{u\cdot v}{v\cdot v}\,v = \frac{6}{2}(1,1) = 3(1,1) = (3,3).
$$

### 2. Perpendicular Component $r$

Subtract the projection from $u$:

$$
r = u - \mathrm{proj}_v\,u = (4,2) - (3,3) = (1,-1).
$$

### 3. Orthogonality Verification

Compute the dot product $r\cdot v$:

$$
r\cdot v = 1\cdot 1 + (-1)\cdot 1 = 1 - 1 = 0.
$$

Since $r\cdot v = 0$, the vector $r=(1,-1)$ is perpendicular to $v=(1,1)$.

### 4. Geometric Explanation

Dropping a perpendicular from the head of $u$ onto the line spanned by $v$ splits $u$ into two orthogonal pieces:

$$
u = \mathrm{proj}_v\,u + r.
$$

Here $\mathrm{proj}_v\,u = (3,3)$ is the shadow (parallel component) of $u$ along the direction $v$, while $r = (1,-1)$ is the perpendicular altitude connecting the tip of that shadow to the tip of $u$. The identity $r\cdot v = 0$ confirms geometrically that the altitude is at a right angle to the direction $v$.
